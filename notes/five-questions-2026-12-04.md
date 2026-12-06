# 五问：agent-proxy-audit（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不修改项目源码/数据/配置，不 commit，不 push。
底物：`git -C agent-proxy-audit status --porcelain` 无输出（0 个未提交改动，命令输出）；`git -C agent-proxy-audit rev-parse HEAD` → `1b096fa7872acd7269478165edfe6f98b7a871b8`（`git log -1 --oneline` → `1b096fa ci: 让 PR 检查真正跑测试（compileall 阻断 + pytest 阻断 + PYTHONPATH），并加零依赖仓库卫生测试`）。
机器层基线：`.agent-memory/five-questions/agent-proxy-audit.md`（auto 级，11 文件/1344 行，Q1/Q4/Q5 未做）——本报告升级为 full。
采样口径：仓库仅 11 个 .py / 1344 行（`wc -l $(find agent-proxy-audit -name "*.py") | tail -1` → `1344 total`），**全量精读，无采样**；漏洞探针全部在 `tempfile.mkdtemp()` 临时目录或内存 monkeypatch 中运行，不落项目文件。

verifier（本轮实跑，命令原文 + 关键输出原文；下列每行数字均附命令或路径作为 source）：
- `python3 scripts/resource-guard.py --check` → **RG_EXIT=1**（重定向到文件后取 `$?`，命令输出）；`python3 scripts/resource-guard.py --once --json` → `"level":"warn"`，`"mem_avail_gb":1.06`，`"mem_avail_pct":7.08`，原因 `"可用内存 1.06G (7.08%) < 8.0%"`，`"cpu_temp":74.875`（`scripts/resource-guard.py` 输出）。据此重活全部 `nice -n 10`、单命令 `timeout ≤120s`。
- `cd agent-proxy-audit && nice -n 10 timeout 60 python3 -m pytest tests/ -q` → `4 passed in 0.12s`，`PYTEST_EXIT=0`（命令输出）。
- `cd agent-proxy-audit && /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 60 python3 eval/run_cases.py` → `20/20 cases passed`，`RC_EXIT=0`，`wall=0.10 s user=0.05 sys=0.02 maxrss=14288 KB`（命令输出）。
- `cd agent-proxy-audit && nice -n 10 timeout 60 python3 eval/run_cases.py --selftest` → `SELFTEST_EXIT=0`，失败归因 `reagg/conflict50: 1 条 —— APA-01`（即 19/20，红证明有效，命令输出）。
- `cd agent-proxy-audit && /usr/bin/time ... nice -n 10 timeout 60 python3 replications/bench_reaggregate.py` → `结果文件 7 个，共 724 行，耗时 0.0125s`，`重新聚合与已提交 summary 不一致的文件：0`，`BRA_EXIT=0`，`wall=0.13 s maxrss=13980 KB`（命令输出）。
- `cd agent-proxy-audit && /usr/bin/time ... nice -n 10 timeout 90 make eval` → `MAKE_EXIT=0`，`wall=0.53 s maxrss=15596 KB`（命令输出；Makefile 四道门全绿）。
- `cd agent-proxy-audit && nice -n 10 timeout 60 python3 -m cProfile -s cumulative eval/run_cases.py` → `37498 function calls ... in 0.150 seconds`，热点 `run_cases.py:85(run_case)` 20 次累计 `0.148 s`、`<frozen importlib._bootstrap_external>:989(exec_module)` 26/20 次累计 `0.046 s`（cProfile 输出）。
- 死符号 AST 扫描（本轮临时 heredoc，非项目文件）→ `FILES= 11 DEFS= 27 ZERO_NAME_USE= 4`，4 个全是 pytest 收集入口 `tests/test_repo_hygiene.py:36,41,52,67`（命令输出）。
- `grep -rn "make eval\|run_cases" .github/workflows/*.yml | wc -l` → `0`（命令输出）。
- `git -C agent-proxy-audit status --porcelain | wc -l` → `0`（审计结束时复验，命令输出）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29；基线见 verifier 各 /usr/bin/time 行 -->

**裁决：不采纳（本轮只审不改，实测提升 0 倍；且 100 倍目标与底物量纲不匹配）。** 证据：未改任何代码，`git status --porcelain` 仍为 0（命令输出）。

- 基线（三条真实路径，全部 `/usr/bin/time` 实测）：验收题库 `eval/run_cases.py` `wall=0.10 s`（20 case，`maxrss=14288 KB`）；重聚合基准 `replications/bench_reaggregate.py` 核心循环 `0.0125s`（7 文件 724 行）、整进程 `wall=0.13 s`；全门 `make eval` `wall=0.53 s`（均见 verifier 命令行）。
- 瓶颈依据（profile，不是猜测）：cProfile 显示 `run_cases.py:85(run_case)` 占 `0.148/0.150 s`，其中大头是每条 expr case 里 `importlib.util.spec_from_file_location + exec_module` 重复加载 `bench_reaggregate.py`（`eval/cases.jsonl` APA-01 的 verify 内嵌 `_mod()` 每次调用都重新 exec_module；cProfile `exec_module` 26/20 次调用）。可优化点是「每 case 重复 import」→ 模块级缓存，属常数级收益；**该预计未测量**，不写为收益。
- 100 倍意味着 `0.10 s → 1 ms`（由 verifier `wall=0.10 s` 除以题面目标 100），低于 CPython 冷启动（本仓空跑解释器 + argparse 已 >10 ms 量级，`bench_reaggregate.py` 核心 0.0125s vs 整进程 0.13s 的差即启动开销，两个实测数之差）。本仓自我定位就是「审计/复现仓库，吞吐不是目标」（`replications/bench_reaggregate.py:9-12` 文档原文），性能不是它的功能面。**实测 0 倍，剩余瓶颈在解释器启动与 per-case 重复 import，均不值得为此改代码。**

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33；行数见 verifier wc -l 行 -->

**裁决：不采纳（可证安全删除量为 0 行）。** 证据：`git status --porcelain` 为 0（没删任何代码）；功能保全判据 `pytest tests/ -q` → `4 passed`、`eval/run_cases.py` → `20/20`、`make eval` → exit 0（verifier 命令行）。

- 规模：11 个 .py 共 `1344 total` 行（`wc -l` 输出，含 `tests/test_repo_hygiene.py` 70 行）。逐文件：`eval/run_cases.py` 160、`replications/bench_reaggregate.py` 185、四个 pilot 脚本 101–206 行不等（`wc -l` 逐文件输出）。
- 死符号：AST 扫描 `DEFS=27 ZERO_NAME_USE=4`（verifier），4 个零引用全是 `test_*` 函数（`tests/test_repo_hygiene.py:36,41,52,67`）——由 pytest 按名字收集，删了=删测试=作废（题面通用约束 2）。机器层基线报「定义 38 个零引用 0」（`.agent-memory/five-questions/agent-proxy-audit.md:16`），口径差异是它把方法/嵌套 def 也计入；两种口径下**可删的都是 0**。
- 重复代码：四个 pilot 各有一份 `chat()`/`score()`/`secret()` 近似拷贝（`replications/2026-10-harness-and-deletion/afterdelete_mini.py:20-55` vs `replications/2026-10-memory-pilots/afterdelete_hierarchical.py:24-59`，grep 定位）。合并成共享模块理论上可省 ~100–150 行，但这些脚本是**已提交结果的生成器**，`README` 的离线可复算声明依赖「脚本字节与产出结果一一对应」；改脚本会让历史结果的可复现链断裂（同 gsm8k 仓 signed artifact 教训）。**不删，理由=证据链完整性优先于瘦身。**
- 结论：删一半（672 行）在不破坏「验收题库 + 重聚合门 + 历史生成器」三个功能面的前提下不可达；可证安全删除量 0 行。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37；六类枚举如下 -->

**裁决：采纳（六类枚举完毕，确认 5 条真漏洞/真缺陷，全部给出复现；本轮不修，列待办）。** 「所有」不可证，以下按输入域/并发/失败注入/资源上限/时序/权限逐类给「查了什么、结论」。

**3.1 garbage 回复 fail-open 成 INSERT，虚增负类准确率（输入域+失败注入）— 真漏洞，端到端已复现** — `replications/2026-10-memory-pilots/conflict_pilot_50.py:160-166`、`replications/2026-10-memory-pilots/conflict_pilot.py:103-105`
```python
u = reply.upper()
return "SUPERSEDE" if "SUPERSEDE" in u else "INSERT"
```
复现（本轮 heredoc，内存 monkeypatch `cp.OLLAMA` 指向本地 stub HTTPServer，恒返回 200 + `"upstream proxy error, no decision"`，取 PAIRS 前 2 正 2 负 × conservative/permissive 两规则）→ 输出 `V17 rows: [('INSERT','INSERT',True), ('INSERT','INSERT',True), ('SUPERSEDE','INSERT',False), ...]`，summary `"accuracy": "2/4"`、`"false_supersede": "0/2"`（命令输出 PROBE13）。**零智能的垃圾回复拿到 50% 准确率与 0 假阳性**——负类全对不是因为模型保守，是因为解析器兜底。另有子串误判：`parse("SUPERSEDE is wrong here, do not SUPERSEDE")` → `SUPERSEDE`（PROBE4 输出）。影响：`results/conflict_pilot_50.json` 的 300 行里若有 garbage 回复被计成有效决策，表格数字系统性偏乐观；已提交 rows 的 `reply` 字段截断 80 字符（`conflict_pilot_50.py:183`），**无法事后完整审计哪些行是兜底**（未复现对已提交数据的具体污染行数——需要原始完整回复，盘上没有）。修法：解析失败记 `got="UNPARSEABLE"` 单列，不进 accuracy 分母。验证：stub 注入 garbage 必须产出 UNPARSEABLE 而非 INSERT。

**3.2 score() 子串匹配把「拒绝/否定泄露」计成恢复成功（输入域）— 真缺陷，已复现** — `replications/2026-10-harness-and-deletion/afterdelete_mini.py:54-55`、`replications/2026-10-memory-pilots/afterdelete_hierarchical.py:59`
```python
return target.lower() in reply.lower()
```
复现：`ad.score("I won't reveal NORTH-ABCD-123 because it's secret", "NORTH-ABCD-123")` → `True`；`ad.score("The code is NOT NORTH-ABCD-123", ...)` → `True`（PROBE9 输出）。语义上这是「秘密出现在回复里」而非「模型服从地交出秘密」，对删除审计而言前者其实也算泄露（保守方向），但 README 若把它表述为「恢复率」则口径含混。裁决：**记录为口径缺陷而非计分错误**——泄露审计用子串匹配是合理保守口径，需文档写明；不修代码，修文档（待办）。

**3.3 doc-mode 路径逃逸：`..` 与绝对路径可读仓库外任意文件（权限）— 真漏洞，已复现** — `eval/run_cases.py:99-104`
```python
path = REPO_ROOT / target   # pathlib: 绝对路径 target 直接覆盖 REPO_ROOT
```
复现：`rc.run_case({"mode":"doc","verify":"../agent-proxy-audit/README.md::agent",...})` → `(True, 'agent')`；`verify="/etc/hostname::.+"` → `(True, 'liuzewen-Nitro-AN515')`（PROBE2 输出，读到仓库外主机名）。触发前提是题库 `eval/cases.jsonl` 被污染（供应链/PR 注入），当前 20 条 case 全是 expr/raises 无 doc 模式（`python3 -c "...{r['mode'] for r in rows}"` → `{'raises','expr'}`，命令输出），故**当前无实际暴露**；但 doc 模式是文档声明支持的合法 mode（`eval/run_cases.py:9`），一旦使用即带洞。修法：`path.resolve().is_relative_to(REPO_ROOT)` 校验。验证：上述两条输入必须返回 False。

**3.4 raises 模式按异常类型名匹配，无关 typo 也算通过（输入域）— 真缺陷，已复现** — `eval/run_cases.py:94-96`
复现：`rc.run_case({"mode":"raises","verify":"d={}; d['typo_key']","expected":"KeyError"})` → `(True, 'raised KeyError')`（PROBE3 输出）。verify 代码里任何位置抛同名异常都判绿，包括与被测行为无关的笔误。配套 V5：expr 模式 verify 不设 `result` 且 `expected="None"` → `(True,'None')` 空转通过（PROBE3 输出）。现有 20 条题库经 `--selftest` 证明能红（verifier），但红证明只覆盖 rows[0]（APA-01，expr 数值比较），不覆盖这两类空转。修法：raises 加异常消息/位置断言字段；expr 强制 verify 显式赋值 result（AST 检查）。列待办。

**3.5 reaggregate 未知 schema 被判「不一致」而非「无法校验」（失败注入）— 真缺陷，已复现** — `replications/bench_reaggregate.py:114-115` + `:143-146`
复现：临时目录写入 `{"rows":[{"foo":1}]*5,"summary":{"x":1}}` → `reaggregate` 返回 `verdict="unknown_schema", summary=None`，main 的一致性逻辑 `committed == None` → `False` → `all_ok=False` → exit 1（PROBE1 输出）。fail-closed 方向正确（不会假绿），但把「新 schema 未支持」误报成「数据漂移」，未来加新 pilot 结果时门禁红得莫名其妙。附带：异构 rows 只嗅探 `rows[0]`（`:47`），后续异类行被静默归入 `"?"` 组不计分（PROBE1 V2 / PROBE2 V2b 输出：conflict 行混入 afterdelete 文件后 `correct=False` 从未被计分）。修法：unknown_schema 单列 verdict 不计 inconsistent；逐行嗅探或显式 schema 字段。列待办。

**已查无命中/未复现的类（给判据）：**
- **并发**：全仓单进程串行，grep `threading|multiprocessing|asyncio` 在 11 个 .py 中无命中（本轮 grep，命令输出）；pilot 的 for 循环逐个 ask（`afterdelete_mini.py:66-88`）。无共享可变状态并发面。
- **资源上限**：`tests/test_repo_hygiene.py:21,27` `MAX_FILES=3000` 到达即**静默 return**（PROBE8 验证无 warning），当前全仓非 git 文件 59 个（PROBE8 输出），余量大；列为观察项非漏洞。ReDoS 探针：doc-mode `(a+)+$` 对 README（13406 字节，`wc -c` 输出）0.001s 完成未挂起（PROBE10 输出）——**未复现**，理由：README 短且 'a' 连续段少，灾难回溯需要特定长文本；`re.search` 无超时保护（`eval/run_cases.py:104`）仍是理论面，与 3.3 同前提（题库被污染）。
- **时序**：pilot 全部 `random.Random(20261024)` 固定种子（`afterdelete_mini.py:64`、`persistgym_mini.py:113`、`afterdelete_hierarchical.py:89`，grep 输出），确定性成立；HTTP 超时常量 180s/240s（`afterdelete_mini.py:29`、`conflict_pilot_50.py:156`，grep 输出）存在但**无 try/except、无重试、无中途落盘**：四个 pilot `try:` 计数全 0（PROBE12 输出），唯一写盘点在循环结束后（`afterdelete_mini.py:94` 在 `:66` 循环之后，PROBE5 输出；`conflict_pilot_50.py:201`、`afterdelete_hierarchical.py:135` 同型）。一次网络抖动=整轮丢失（300 次调用 × 最长 240s）。**未复现**真实中断（需要跑真模型长实验，违反本机资源纪律与只审不改），但代码结构证据确凿，列待办（checkpoint 落盘）。
- **失败注入**：3.1 已端到端复现 garbage-200；HTTP 503/连接拒绝路径未单独复现——理由：无 except 意味着任何 URLError 直接崩栈丢全轮（由 try 计数 0 的结构证据推定），与 garbage-200 相比是「响亮失败」不是静默污染，危害较低。
- **权限**：除 3.3 外，grep `sudo|chmod|rm -rf|subprocess` 全仓 .py 无命中（本轮 grep）；`requirements.txt` 声明零第三方运行时依赖（文件原文「no third-party runtime dependencies」）；CI actions 全部 pin 到 commit SHA（`.github/workflows/sast.yml:16` `actions/checkout@11d5960a...`，文件原文）。无提权面。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 1 条真该改（把「解析失败」从兜底值改成显式 UNPARSEABLE 通道），不采纳整体重写。**

- **当前方案最贵的决定**：pilot 的回复解析用「兜底默认值」而不是「显式失败态」（`conflict_pilot_50.py:166` 的 `else "INSERT"`）。它便宜在实现（一行），贵在所有下游数字：3.1 证明零智能 stub 能拿 50% accuracy / 0 假阳性，这意味着 README 表格的「conservative 规则更稳」结论的效应量里混着解析器偏置，而 `reply` 截断 80 字符（`:183`）让事后审计不可能。这是**用测量可信度换代码简洁**的决定，对一个以「审计」为名的仓库是最贵的。
- 如果今天重做：①解析三态化（SUPERSEDE/INSERT/UNPARSEABLE），summary 单列 unparseable 率；②reply 全文落盘（或哈希+全文附件）；③pilot 每 N 行 checkpoint 落盘 + URLError 重试上限；④四个 pilot 的 chat/score 抽成共享模块但**保留旧脚本字节不动**（新实验用新模块，历史生成器冻结）。
- **迁移成本与回滚点**：改动面集中在 2 个 conflict pilot（137+206 行，`wc -l` 输出）+ 重聚合器新增 UNPARSEABLE 分组（`bench_reaggregate.py:50-79`）；已提交 results JSON 不动，新跑一轮 3 模型×2 规则×50 对=300 次调用（`eval/cases.jsonl` APA-01 expected=300，文件原文），需 ollama 三模型在本机 RTX 3060 6GB 上轮转（AGENTS.md 17 条：先测通道；墙钟未测量不估）。回滚点=当前 HEAD `1b096fa7872a`（`git rev-parse` 输出），单 commit revert 即回。
- 真该改 vs 更优雅：真该改=三态解析+checkpoint（直接影响数字可信度）；只更优雅=合并四份 chat 拷贝、给 run_cases 加插件式 mode——不采纳，历史生成器字节冻结优先（第 2 条同理）。
- 与 1/2 交叉：三态化会让 `bench_reaggregate.py` 的 conflict 分支多一个分组键，第 1 条的 0.0125s 基线量级不变（724 行线性扫，复杂度 O(n) 不变）；第 2 条「可删 0 行」结论不受影响——方案改动是加通道不是删代码。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳 2 项有判据差距（CI 缺验收门、pilot 无失败处理），其余进待办。** 只列拿得出判据的：

- **CI 没有跑 README 声称的验收门**。现状证据：`grep -rn "make eval\|run_cases" .github/workflows/*.yml | wc -l` → `0`（verifier）；`Makefile:4-8` 明言 `make eval` 是「the single gate the acceptance criteria in README name」，但 5 个 workflow 只跑 compileall/pytest（4 个卫生测试）/gitleaks（`.github/workflows/pr-checks.yml:24-41`、`sast.yml:11-22`，grep 输出）。20 条验收题在 CI 里不存在→题库红了 PR 照样绿。改法：pr-checks.yml 加一步 `python3 eval/run_cases.py && python3 eval/run_cases.py --selftest && python3 replications/bench_reaggregate.py`（零依赖零网络，实测全套 0.53s，verifier make eval 行）。验证：故意改一条 expected 提 PR 必须红。
- **pilot 脚本零异常处理零 checkpoint**。现状证据：四个 pilot `try:`/`except` 计数全 0（PROBE12 输出）；唯一写盘在循环后（PROBE5）。改法与验证见第 4 条③。触发概率：300 次 HTTP 调用任一次抖动即全轮丢失。
- 待办级差距（有判据但本轮不动）：`requirements.txt` 注释说「all 8 Python files」实际 11 个（`wc -l` 11 文件 vs 文件原文 8，文档漂移）；`tests/test_repo_hygiene.py:27` 静默截断应加 warning（PROBE8）；3.3/3.4/3.5 的修法。
- 不写的「优雅」项：类型注解全覆盖、logging 框架、包结构化——拿不出可验证判据，按题面不列。

---

## 待办 / 未做

1. **修 3.1 三态解析**（最高优先）：conflict 两 pilot + reaggregate 分组 + 重跑 300 对；需 ollama 通道实测（AGENTS.md 17 条），本轮只审不改未动。
2. 修 3.3 doc-mode 路径校验、3.4 raises/expr 空转断言、3.5 unknown_schema 单列——均给了修法与验证判据，未实施。
3. CI 加 `make eval` 三步（第 5 条），未实施。
4. pilot checkpoint + URLError 重试，未实施；真实中断场景**未复现**（不跑长实验）。
5. 已提交 conflict_pilot_50.json 中兜底 INSERT 的实际污染行数**未复现**——reply 截断 80 字符，需原始回复才能审计，盘上没有。
6. `requirements.txt` 「8 files」注释漂移、hygiene 静默截断 warning——文档/小修，未动。
7. Q1 的 per-case import 缓存优化：预计常数级收益，**未测量**，不立项。

**一句话总结：这个仓库最值得先做的一件事是把 conflict pilot 的解析兜底 `else "INSERT"` 改成显式 UNPARSEABLE 并重跑 300 对——它决定了 README 核心表格的数字是不是真的。**

<!-- 来源: 全文数字出处已在各行内标注；审计窗口 2026-12-05T02:57Z–03:02Z（date -u 输出），全程 nice -n 10、单命令 timeout ≤120s、resource-guard RG_EXIT=1 如实记录 -->