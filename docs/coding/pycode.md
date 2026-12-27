# pycode


## pip
pip 是 Python 包管理工具，该工具提供了对Python 包的查找、下载、安装、卸载的功能。

`sudo apt-get install python-pip`

`sudo pip install future`

<iframe src="/assets/pdf/test-nonsense-word.pdf" width="100%" height="650"></iframe>

### Windows 推荐写法（重点，规避PATH报错）
Windows 经常出现直接敲 `pip` 提示找不到命令，优先使用 `py -m pip`，

它会通过 Python 启动器调用对应环境的 pip，不容易环境错乱。

`py -m pip --version`

`py -m pip install mkdocs`