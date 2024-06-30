# Current Development Specs

## Hardware
No specialized hardware is required.

## Software
* [Windows 11 (latest)](https://www.microsoft.com/software-download/windows11)
* [PyCharm Community (latest)](https://www.jetbrains.com/pycharm/download)
* [Python 3 (latest)](https://www.microsoft.com/store/productId/9NCVDN91XZQP?ocid=pdpshare)

Note: developing PyWwise on macOS or Linux is possible, but not recommended.

# PyCharm Project Setup

## Interpreter
**It is mandatory that you use a Virtual Environment as the interpreter for this project**. If you are unfamiliar with PyCharm and/or Virtual Environments, follow [these steps](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html). When creating the interpreter, **make sure its name is "Python 3 (PyWwise)"**; otherwise, you will see unintended changes in your repo. After creating your new Virtual Environment, **you must install all [dependencies](https://github.com/matheusvilano/PyWwise/wiki/IDE-Setup#dependencies) in order for PyWwise modules to function correctly**.

### Dependencies
PyWwise relies on some modules which are not built into Python 3; you must install all dependencies (3rd-party packages) into your Virtual Environment. There are a few ways to go about installing dependencies; it is recommended that you pick one of these methods:
* [`requirements.txt`](https://www.jetbrains.com/help/pycharm/managing-dependencies.html#apply_dependencies) **(recommended)**
* [`pyproject.toml`](https://www.jetbrains.com/help/pycharm/pyproject-toml-support.html#install-missing-packages) (requires [Poetry](https://pypi.org/project/poetry/))
* [`Pipfile.lock`](https://www.jetbrains.com/help/pycharm/using-pipfile.html#pipenv-requirements) (requires [Pipenv](https://pypi.org/project/pipenv/))

## Code Style Settings
Code Style settings are project-specific and shared via Git and **must be used by all collaborators** - they should be automatically active once you open the PyWwise project with PyCharm. If you would like to double-check, open your **Settings** and navigate to [`File | Settings | Editor | Code Style | Python`](jetbrains://Python/settings?name=Editor--Code+Style--Python); the property **Scheme** should say **"Project"**. Important note: changes to Code Style settings are not usually allowed - so if you see any while staging your changes, discard them.

## Recommended Plugins
* [VSCode Keymap](https://plugins.jetbrains.com/plugin/12062-vscode-keymap)
* [Material Theme UI Lite](https://plugins.jetbrains.com/plugin/12124-material-theme-ui-lite)
* [CamelCase](https://plugins.jetbrains.com/plugin/7160-camelcase)
* [JetBrains AI Assistant](https://plugins.jetbrains.com/plugin/22282-jetbrains-ai-assistant)