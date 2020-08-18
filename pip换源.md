Welcome to the pip- wiki!
# 临时使用：
可以在使用pip的时候加参数-i https://pypi.tuna.tsinghua.edu.cn/simple
* 例如：pip install **-i https://pypi.tuna.tsinghua.edu.cn/simple** gevent
* 就会从清华这边的镜像去安装gevent库。
* 阿里源地址为https://mirrors.aliyun.com/pypi/simple

# 长久使用：

升级 pip 到最新的版本 (>=10.0.0) 后进行配置：
* #升级pip
* pip install pip -U
* #配置
* pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple