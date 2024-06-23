# Current Development Specs

## Hardware
No specialized hardware is required.

## Software
* [Windows 11 (latest)](https://www.microsoft.com/software-download/windows11)
* [PyCharm Community (latest)](https://www.jetbrains.com/pycharm/download)
* [Python 3 (latest)](https://www.microsoft.com/store/productId/9NCVDN91XZQP?ocid=pdpshare)

# PyCharm Project Setup

## Interpreter
It is mandatory that you use a Virtual Environment for this project. Follow these steps in PyCharm:
1) Navigate to [`File | Settings | Project: PyWwise | Python Interpreter`](jetbrains://Python/settings?name=Project%3A+PyWwise--Python+Interpreter).
2) Click the `Add interpreter ↓` link beside the `Python Interpreter` dropdown menu.
3) Select the option `Add Local Interpreter...`.
4) In the `Add Python Interpreter` window, select `Virtualenv Environment` on the left-side panel.
5) Set the `Environment` option to `New`, assuming you do not already have a virtual environment set up.
6) Make sure `Location` points to a folder called `venv` that exists in the root folder of your cloned PyWwise project (e.g. `W:/MatheusVilano/PyWwise/venv`).
7) If the `Base Interpreter` is not already selected, click the dropdown menu and select the latest version of Python 3.
8) Make sure `Inherit global site-packages` is unticked (set to `false`).
9) Hit the `OK` button at the bottom-right corner of the same `Add Python Interpreter` window.
10) [Install dependencies](https://github.com/matheusvilano/PyWwise/wiki/IDE-Setup#dependencies).

## Dependencies
* [`waapi-client`](https://pypi.org/project/waapi-client/) (latest)

## Required Settings
* [`File | Settings | Project: PyWwise | Python Interpreter`](jetbrains://Python/settings?name=Project%3A+PyWwise--Python+Interpreter)

## Code Style Settings
Navigate to [`File | Settings | Editor | Code Style | Python`](jetbrains://Python/settings?name=Editor--Code+Style--Python)
** `Settings/Editor/Code Style/Python/Tabs and Indents/Use tab character`: `true`
** `Settings/Editor/Code Style/Python/Tabs and Indents/Use tab character/Smart tabs`: `true`

## Recommended Plugins
* [VSCode Keymap](https://plugins.jetbrains.com/plugin/12062-vscode-keymap)
* [Material Theme UI Lite](https://plugins.jetbrains.com/plugin/12124-material-theme-ui-lite)
* [CamelCase](https://plugins.jetbrains.com/plugin/7160-camelcase)
* [JetBrains AI Assistant](https://plugins.jetbrains.com/plugin/22282-jetbrains-ai-assistant)