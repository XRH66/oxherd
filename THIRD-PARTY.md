# 随 Oxherd 分发的第三方组件

以下组件随安装包分发，除表里注明的以外运行代码没有改动，只删掉了运行时用不到的文件：其他平台的文件、类型声明和源码、调试文件、测试、示例和说明文档，以及重复的 DLL。各自适用其原有许可证。完整许可证文本见各组件目录（`node/LICENSE`、`git/LICENSE.txt`、`npm/node_modules/*/LICENSE` 等）。

| 组件 | 版本 | 许可证 | 下载来源 | 源码 |
|---|---|---|---|---|
| Node.js | 24.22.3 | MIT | https://nodejs.org/dist/v24.22.3/node-v24.22.3-win-x64.zip | https://github.com/nodejs/node/tree/v24.22.3 |
| Git for Windows（PortableGit） | 2.55.0.windows.3 | GPL-2.0（含其他自由软件组件，许可证见 git/LICENSE.txt） | https://github.com/git-for-windows/git/releases/download/v2.55.0.windows.3/PortableGit-2.55.0.3-64-bit.7z.exe | https://github.com/git-for-windows/git/tree/v2.55.0.windows.3 |
| rg | 16.0.0 | MIT 或 Unlicense | https://github.com/BurntSushi/ripgrep/releases/download/16.0.0/ripgrep-16.0.0-x86_64-pc-windows-msvc.zip | 同下载来源所在仓库 |
| fd | 10.5.2 | MIT 或 Apache-2.0 | https://github.com/sharkdp/fd/releases/download/v10.5.2/fd-v10.5.2-x86_64-pc-windows-msvc.zip | 同下载来源所在仓库 |
| jq | 1.8.2 | MIT | https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-windows-amd64.exe | 同下载来源所在仓库 |
| uv | 0.14.0 | MIT 或 Apache-2.0 | https://github.com/astral-sh/uv/releases/download/0.14.0/uv-x86_64-pc-windows-msvc.zip | 同下载来源所在仓库 |
| @earendil-works/pi-coding-agent | 1.11.0 | MIT | npm | npm 包内 |
| @jmfederico/pi-web | 1.202612.6 | MIT | npm | npm 包内 |
| pi-mcp-extension | 1.16.21 | MIT | npm | https://github.com/irahardianto/pi-mcp-extension.git |
| pi-deepseek-cache | 0.6.3 | MIT | npm | https://github.com/ruanbw/pi-deepseek-cache.git |
| pi-subagents | 0.90.0 | MIT | npm | https://github.com/nicobailon/pi-subagents.git |
| pi-background-tasks | 2.8.0 | ISC | npm | https://github.com/ismailsaleekh/pi-background-tasks.git |
| @silurus/ooxml（Word、Excel、PPT 预览；改过中文日期格式） | 0.92.0 | MIT | npm | https://github.com/yukiyokotani/office-open-xml-viewer.git |
| three（右栏 3D 模型交互预览器，按需加载） | 0.188.0 | MIT | npm | https://github.com/mrdoob/three.js.git |
| speedtree/graph.py（SpeedTree 节点图解析，Copyright 2026 Long Hao） | — | MIT（完整文本见 `resources/workspace/connectors/speedtree/graph.LICENSE.txt`） | 随安装包 | 随安装包 |

## 工具包

工具包不在安装包里，由程序单独下载（[tools-1](https://github.com/XRH66/oxherd/releases/tag/tools-1)）。都是官方发布的原版，没有改动，各自适用其原有许可证。许可证文本：`powershell/LICENSE.txt`、`powershell/ThirdPartyNotices.txt`、`python/LICENSE.txt`、`python/Lib/site-packages/*.dist-info/`、`bin/7-Zip-License.txt`。

| 组件 | 版本 | 许可证 | 下载来源 | 源码 |
|---|---|---|---|---|
| PowerShell | 7.7.1 | MIT | https://github.com/PowerShell/PowerShell/releases/download/v7.7.1/PowerShell-7.7.1-win-x64.zip | https://github.com/PowerShell/PowerShell/tree/v7.7.1 |
| Python（python-build-standalone） | 3.12.16 | PSF-2.0（含其他自由软件组件，许可证见 python/LICENSE.txt） | https://github.com/astral-sh/python-build-standalone/releases/download/20261215/cpython-3.12.16%2B20261215-x86_64-pc-windows-msvc-install_only_stripped.tar.gz | https://github.com/astral-sh/python-build-standalone/tree/20261215 |
| 7-Zip（7za.exe，改名为 7z.exe） | 26.06 | LGPL-2.1-or-later（部分代码 BSD-3-Clause） | https://github.com/ip7z/7zip/releases/download/26.06/7z2606-extra.7z | https://github.com/ip7z/7zip/tree/26.06 |
| pillow | 13.0.0 | MIT-CMU | https://files.pythonhosted.org/packages/ff/cd/73a79ecdc822076002eb24b5e1e4a530b0bb5310fcb6d239abbec877110b/pillow-13.0.0-cp312-cp312-win_amd64.whl | PyPI 包内 |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | https://files.pythonhosted.org/packages/d1/71/b1ce51834c21020d189332979d38ba7350eb6cd7ca8c8ec424a663b0ca6f/numpy-2.5.5-cp312-cp312-win_amd64.whl | PyPI 包内 |
| lxml | 6.2.1 | BSD-3-Clause | https://files.pythonhosted.org/packages/37/bd/822783f1e397ccb35974250e765e7cb9b727ca0716a35b82c4be47cb9239/lxml-6.2.1-cp312-cp312-win_amd64.whl | PyPI 包内 |
| openpyxl | 3.1.5 | MIT | https://files.pythonhosted.org/packages/c0/da/977ded879c29cbd04de313843e76868e6e13408a94ed6b987245dc7c8506/openpyxl-3.1.5-py2.py3-none-any.whl | PyPI 包内 |
| et-xmlfile | 2.0.0 | MIT | https://files.pythonhosted.org/packages/c1/8b/5fe2cc11fee489817272089c4203e679c63b570a5aaeb18d852ae3cbba6a/et_xmlfile-2.0.0-py3-none-any.whl | PyPI 包内 |
| python-docx | 1.2.0 | MIT | https://files.pythonhosted.org/packages/d0/00/1e03a4989fa5795da308cd774f05b704ace555a70f9bf9d3be057b680bcf/python_docx-1.2.0-py3-none-any.whl | PyPI 包内 |
| python-pptx | 1.0.2 | MIT | https://files.pythonhosted.org/packages/d9/4f/00be2196329ebbff56ce564aa94efb0fbc828d00de250b1980de1a34ab49/python_pptx-1.0.2-py3-none-any.whl | PyPI 包内 |
| xlsxwriter | 3.3.7 | BSD-2-Clause | https://files.pythonhosted.org/packages/ec/ae/fff452ce6310e87e8b94ea9b941123320b0b1567367466afab7c9ef8d60c/xlsxwriter-3.3.7-py3-none-any.whl | PyPI 包内 |
| typing-extensions | 4.16.0 | PSF-2.0 | https://files.pythonhosted.org/packages/49/d3/b8441a820a491ddfc024b0b0cf0393375b75ea13866d9c66727e54c2fc80/typing_extensions-4.16.0-py3-none-any.whl | PyPI 包内 |
| pypdf | 7.4.2 | BSD-3-Clause | https://files.pythonhosted.org/packages/22/9e/d1dfa9f3fe72390050fff365c34137aab93f9d46771046fdd33ba0281ada/pypdf-7.4.2-py3-none-any.whl | PyPI 包内 |
| requests | 2.34.2 | Apache-2.0 | https://files.pythonhosted.org/packages/a0/f4/c67b0b3f1b9245e8d266f0f112c500d50e5b4e83cb6f3b71b6528104182a/requests-2.34.2-py3-none-any.whl | PyPI 包内 |
| urllib3 | 2.8.1 | MIT | https://files.pythonhosted.org/packages/2a/6c/4df62db7d535c9b55abf7dfc92f86f15234eb82f7f45ce9ffc2be9f70743/urllib3-2.8.1-py3-none-any.whl | PyPI 包内 |
| idna | 3.22 | BSD-3-Clause | https://files.pythonhosted.org/packages/30/a7/caf58945e4b58d65a2e1600a58874c054186ed409c4ea39de423a0862dcb/idna-3.22-py3-none-any.whl | PyPI 包内 |
| certifi | 2026.11.20 | MPL-2.0 | https://files.pythonhosted.org/packages/6d/39/5eec3296860b94ac20bb8ed807725b88f6adfab3f343df592afd975f5f86/certifi-2026.11.20-py3-none-any.whl | PyPI 包内 |
| charset-normalizer | 3.5.3 | MIT | https://files.pythonhosted.org/packages/82/78/7913aa5816c1606298274f47caf208efdd4245a0da1e309a13e518cc007b/charset_normalizer-3.5.3-cp312-cp312-win_amd64.whl | PyPI 包内 |
