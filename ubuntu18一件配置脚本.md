# ubuntu系统最初安装后一键配置脚本
系统要求:ubuntu系列

本脚本包括,更新脚本,bashrc变量,vim脚本的初始化配置

# 下载并运行
bash <(curl -L "https://raw.githubusercontent.com/i-curve/Bash/master/shell/ubuntu.sh")

# 注意事项
其中vim安装了vim-plug插件管理器,里面的插件还需要进入vim去安装
vim ~/.vimrc
PlugInstall  #安装命令