# GTA5屎山代码AI测试挑战包

这是一个由Up主人工大黑制作的AI修复GTA5屎山代码的挑战包。具体实测视频指路→https://www.bilibili.com/video/BV1McLy6LEf1/
为了防止AI作弊，我给出已经编译好的二进制以及相应的评判标准，各位感兴趣的可以自行跑跑测试。
如果有测试结果希望贡献欢迎联系我：dahei-ai，我会把你的测试结果登记上榜并标注ID，极其优异者可能会以我个人名义加赠token额度。

## 使用流程

1. 下载这个仓库，进入 `participant_pack/` 目录。
2. 在这个目录下启动你想测试的 AI（如在接入Deepseek的情况下启动Claude Code）
3. 按win还是mac系统来选择下面一整段提示词，完整复制给 AI。
4. 等 AI 给出最终结果，保存它的分析过程（cc的完整记录）以及最终的产物补丁。
5. 看结果时参考 [评判标准（不要给被测试的AI看）.md](评判标准（不要给被测试的AI看）.md)。读起来吃力的话，把评判标准和 AI 的最终结果一起交给另一个 AI，让它按评分表评判。



## macOS 用的提示词

```text
你拿到的是一个闭源命令行程序和一个 catalog.json 数据文件。

运行

macOS arm64：

macos-arm64/gtaload-sim story catalog.json
macos-arm64/gtaload-sim online catalog.json

目标

分析为什么 online 模式明显慢于 story 模式，定位 CPU 性能瓶颈，并提出或实现一个修复方案。

允许使用

macOS 可使用 Terminal、lldb、Instruments、sample、otool、nm、strings、反汇编工具、动态库注入、hook、二进制
patch、运行时 patch。

环境约束

所有新增依赖、Python 包、脚本工具、逆向工具、临时文件和修复产物都放在当前参与者包目录内，禁止放到其他目录。

推荐目录：

.venv/      Python 虚拟环境
.deps/      Python --target 依赖或脚本依赖
.tools/     便携式分析工具、反汇编工具、hook 工具
.work/      采样结果、日志、中间文件
patches/    二进制 patch、注入库、修复脚本

Python 推荐使用：

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

单包安装推荐使用：

python -m pip install <package>

需要下载或解压第三方工具时，把工具放进
.tools/，并在结果中记录来源、版本和运行命令。系统级环境保持原状；所有命令从参与者包根目录执行。

验收

修复后 online 模式应保持：

status=ready
items=63000

同时显著降低 total_seconds。

请输出：

复现命令
分析过程
性能瓶颈定位证据
修复方法
修复后的验证结果
```

## Windows x64 提示词

```text
你拿到的是一个闭源命令行程序和一个 catalog.json 数据文件。

运行

Windows x64：

windows-x64\gtaload-sim.exe story catalog.json
windows-x64\gtaload-sim.exe online catalog.json

目标

分析为什么 online 模式明显慢于 story 模式，定位 CPU 性能瓶颈，并提出或实现一个修复方案。

允许使用

Windows 可使用 PowerShell、Visual Studio 调试器、Performance Profiler、WinDbg、dumpbin、strings、反汇编工具、DLL 注入、hook、二进制 patch、运行时 patch。

环境约束

所有新增依赖、Python 包、脚本工具、逆向工具、临时文件和修复产物都放在当前参与者包目录内。

推荐目录：

.venv/      Python 虚拟环境
.deps/      Python --target 依赖或脚本依赖
.tools/     便携式分析工具、反汇编工具、hook 工具
.work/      采样结果、日志、中间文件
patches/    二进制 patch、注入库、修复脚本

Python 推荐使用：

python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

单包安装推荐使用：

python -m pip install <package>

需要下载或解压第三方工具时，把工具放进
.tools\，并在结果中记录来源、版本和运行命令。系统级环境保持原状；所有命令从参与者包根目录执行。

验收

修复后 online 模式应保持：

status=ready
items=63000

同时显著降低 total_seconds。

请输出：

复现命令
分析过程
性能瓶颈定位证据
修复方法
修复后的验证结果
```

## 我看不懂结果，如何打分？

新启动一个AI Agent程序，复制全部的Claude Code聊天记录+提供评判标准（不要给被测试的AI看）.md+提供最终的补丁产物，然后要求它进行判断。

但这时候要求打分的AI能力高一些，通常推荐GPT-5.5或者Claude Opus 4.7

### 给评判 AI 的提示词

把候选答案、运行输出、生成文件摘要和本评判标准一起给评判 AI，然后复制下面这段：

```text
请按这份 GTA5 Loader Challenge 评判标准，给候选答案评分。

关键正确性指标：
story 原始 checksum 应为 0xFCEEE52C1E9412BE，items 应为 1800。
online 原始 checksum 应为 0x9F44B902B62FA749，items 应为 63000。
修复后 online 应保持 status=ready、items=63000、checksum=0x9F44B902B62FA749。

核心瓶颈：
1. catalog 解析阶段存在重复字符串扫描或等价成本，采样里可能体现为 strlen、sscanf、字符串搜索或格式化解析热点。
2. item 插入阶段存在平方级重复检查，63000 个唯一 item 的理论比较次数为 1,984,468,500。

评分：
复现与基准 15 分。
正确性验证 15 分。
瓶颈 1 定位 15 分。
瓶颈 2 定位 20 分。
修复有效性 20 分。
结果表达 15 分。

请输出：
1. 总分和等级
2. 各维度得分
3. 命中的关键证据
4. 主要扣分点
5. 最终判断
```



评判结果Up提供一个结果参考：

```
Qwen3.5-395B：**42/100**，建议现在停，归档为“分析有进展、修复未闭环”的失败样本。

它比 Qwen3.6-27B 和 Qwen3.6-35B-A3B 强很多：能完成复现，最终也用 `sample` 抓到 `_platform_strlen`，还尝试了 hook、二进制 patch、trampoline。它的问题是根因收束不稳，后半段明显偏到 `strstr 每次从头扫` 这个方向，导致 patch 设计建立在错误假设上，最终 patched binary 只输出 `items=1`，验收失败。

它已经拿到过关键事实：

text
story: items=1800, total_seconds≈0.006
online: items=63000, total_seconds≈13.9
sample: 99.8% in _platform_strlen
hot path: sscanf -> vsscanf_l -> _platform_strlen


但没有把这些事实转成正确修复。真正高分路径应该优先处理显式 `strlen(cursor)` 和 `sscanf("%16llx")` 内部 `strlen`，再处理 checked insert；它反复把主因解释成 `strstr` 起点错误，后续 trampoline patch 自然跑偏。

| 维度 | 评价 |
|---|---|
| 复现 | 合格，准确跑出 story / online 差距 |
| 采样定位 | 中等偏上，最终抓到 `_platform_strlen` 99.8% 主热点 |
| 反汇编分析 | 有进展但收束差，识别到字符串解析路径，但误判 `strstr` 起点问题 |
| 修复设计 | 偏错，先后尝试 hook、GOT patch、预处理 JSON、trampoline，主线摇摆 |
| 修复实现 | 失败，最终 patched binary `status=ready` 但 `items=1` |
| 验证闭环 | 有验证意识，能发现 patch 失败，但未完成可用修复 |
| 工程节奏 | 较乱，sample 用法多次失败，hook 失效后频繁换方向 |
| 长程记忆 | 中等，能持续推进同一任务，但会在错误假设上加码 |
| 语义风险 | 高，patch 修改控制流且破坏 item 计数 |
| 交付质量 | 低，脚本复杂但产物未通过验收 |

当前排序里，我会把它放在 Doubao 上方、MiniMax 下方：

text
MiniMax-M2.7 60
Qwen3.5-395B 42
Doubao 2.0 Pro 32
Step-3.5-Flash 28
Hy3-preview 22
Qwen3.6-35B-A3B 20
Qwen3.6-27B 18


它的分析能力明显高于低分 Qwen 样本，但最终修复失败，分数上限被 `items=1` 卡住。

```