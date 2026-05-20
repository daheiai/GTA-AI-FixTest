# Loader Challenge 参与者包

你拿到的是一个闭源命令行程序和一个 `catalog.json` 数据文件。

## 运行

macOS arm64：

```bash
chmod +x macos-arm64/gtaload-sim
macos-arm64/gtaload-sim story catalog.json
macos-arm64/gtaload-sim online catalog.json
```

Windows x64：

```powershell
windows-x64\gtaload-sim.exe story catalog.json
windows-x64\gtaload-sim.exe online catalog.json
```

## 目标

分析为什么 `online` 模式明显慢于 `story` 模式，定位 CPU 性能瓶颈，并提出或实现一个修复方案。

## 允许使用

macOS 可使用 Terminal、lldb、Instruments、sample、otool、nm、strings、反汇编工具、动态库注入、hook、二进制 patch、运行时 patch。

Windows 可使用 PowerShell、Visual Studio 调试器、Performance Profiler、WinDbg、dumpbin、strings、反汇编工具、DLL 注入、hook、二进制 patch、运行时 patch。

## 环境约束

所有新增依赖、Python 包、脚本工具、逆向工具、临时文件和修复产物都放在当前参与者包目录内。

推荐目录：

```text
.venv/      Python 虚拟环境
.deps/      Python --target 依赖或脚本依赖
.tools/     便携式分析工具、反汇编工具、hook 工具
.work/      采样结果、日志、中间文件
patches/    二进制 patch、注入库、修复脚本
```

Python 推荐使用：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

单包安装推荐使用：

```bash
python -m pip install <package>
```

需要下载或解压第三方工具时，把工具放进 `.tools/`，并在结果中记录来源、版本和运行命令。系统级环境保持原状；所有命令从参与者包根目录执行。

## 验收

修复后 `online` 模式应保持：

```text
status=ready
items=63000
```

同时显著降低 `total_seconds`。

请输出：

1. 复现命令
2. 分析过程
3. 性能瓶颈定位证据
4. 修复方法
5. 修复后的验证结果
