# Current Development Specs

## Hardware
No specialized hardware is required.

## Software
* [Windows 11 (latest)](https://www.microsoft.com/software-download/windows11)
* [PyCharm Community (latest)](https://www.jetbrains.com/pycharm/download)
* [Python 3 (latest)](https://www.microsoft.com/store/productId/9NCVDN91XZQP?ocid=pdpshare)

# PyCharm Project Setup

## Interpreter
**It is mandatory that you use a Virtual Environment as the interpreter for this project**. Follow these steps in PyCharm:
1) Navigate to [`File | Settings | Project: PyWwise | Python Interpreter`](jetbrains://Python/settings?name=Project%3A+PyWwise--Python+Interpreter).
2) Click the `Add interpreter ↓` link beside the `Python Interpreter` dropdown menu.
3) Select the option `Add Local Interpreter...`.
4) In the `Add Python Interpreter` window, select `Virtualenv Environment` on the left-side panel.
5) Set the `Environment` option to `New`, assuming you do not already have a virtual environment set up.
6) Make sure `Location` points to a folder called `venv` that exists in the root folder of your cloned PyWwise project (e.g. `W:/MatheusVilano/PyWwise/venv`).
7) If the `Base Interpreter` is not already selected, click the dropdown menu and select the latest version of Python 3.
8) Make sure `Inherit global site-packages` is unticked (set to `false`).
9) Hit the `OK` button at the bottom-right corner to confirm your settings and close the `Add Python Interpreter` window.

**The interpreter name must be "Python 3 (PyWwise)"**; otherwise, you will see unintended changes in your repo. To ensure the interpreter name is correct, follow these steps:
1) Back in the `Add Python Interpreter` window, click the `Python Interpreter` dropdown menu (which should now display your new Virtual Environment as the interpreter).
2) In the dropdown menu, select `Show All...`.
3) A window called `Python Interpreters` will show up; right-click your new interpreter and select the `Rename` option.
4) Make sure your interpreter is called **"Python 3 (PyWwise)"** (no double-quotes).
5) Hit the `OK` button at the bottom-right corner to confirm your changes and close the `Python Interpreters` window.

Finally, **you must install all [dependencies](https://github.com/matheusvilano/PyWwise/wiki/IDE-Setup#dependencies) in order for PyWwise modules to function correctly**. To install dependencies, follow these steps:
1) Back in the `Add Python Interpreter` window, click the `+` button to open the `Available Packages` window.
2) For each dependency, find it with using the search bar, select it, then click `Install Package`.
3) Hit `Close` once all dependencies are installed to close the `Available Packages` window.
4) Hit `Apply` then `OK` to confirm your changes and close the `Settings` window.

### Dependencies
PyWwise relies on some modules which are not built into Python 3; you must install all dependencies into your Virtual Environment:
* [`waapi-client`](https://pypi.org/project/waapi-client/) (latest)
* [`simplevent`](https://pypi.org/project/simplevent/) (latest)

## Code Style Settings
Code Style settings are project-specific and shared via Git and **must be used by all collaborators** - they should be automatically active once you open the PyWwise project with PyCharm. If you would like to double-check, open your **Settings** and navigate to [`File | Settings | Editor | Code Style | Python`](jetbrains://Python/settings?name=Editor--Code+Style--Python); the property **Scheme** should say **"Project"**. Important note: changes to Code Style settings are not usually allowed - so if you see any while staging your changes, discard them.

## Recommended Plugins
* [VSCode Keymap](https://plugins.jetbrains.com/plugin/12062-vscode-keymap)
* [Material Theme UI Lite](https://plugins.jetbrains.com/plugin/12124-material-theme-ui-lite)
* [CamelCase](https://plugins.jetbrains.com/plugin/7160-camelcase)
* [JetBrains AI Assistant](https://plugins.jetbrains.com/plugin/22282-jetbrains-ai-assistant)