# Surge iOS 模块维护手册

## 从安装入口开始

模块面向 Surge iOS，涵盖网络基础设置、常用面板和日常工具。先沿 [README](../README.md) 找到目标模块，确认安装条件和对应脚本。保留现有文件路径与安装兼容性。

    git rev-parse HEAD
    git ls-files 'README*' '*.sgmodule' '*.js' '.github/workflows/*'
    git diff --check HEAD
    node scripts/validate-modules.mjs
    node --test tests/*.test.mjs

对照 [Validate Surge modules](../.github/workflows/validate.yml) 确认实际触发分支、运行时和可在本地执行的检查。若目标为独立 JavaScript 文件，设置 SCRIPT 为已跟踪的相对路径，再按项目指定的 Node.js 版本执行：

    git ls-files --error-unmatch -- "$SCRIPT"
    node --check "$SCRIPT"

## 验收与回退

- 核对文件名、模块头、最低支持版本与引用，保留上游许可和署名。语法检查不等于 Surge 运行时通过。
- 在已授权的隔离配置中用虚构输入检查开关、缺省选项与关闭后的行为。记录客户端版本和未覆盖项。
- 发布由模块维护人核准。发生回归先在测试配置中停用受影响模块，再提议还原匹配的模块和脚本版本，不改无关配置。
