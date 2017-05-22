# 怎样使用FTP客户端？

## Linux/macOS

1. `git clone https://github.com/excelle08/FTPClient`
2. `cd FTPClient`
3. `sudo pip install -r requirements.txt`
4. [启动FTP服务器](https://github.com/helloqiu/AsyncFTP/wiki/%E6%80%8E%E6%A0%B7%E8%BF%90%E8%A1%8C)后运行 `python3 app.py`
5. 在浏览器打开 `http://127.0.0.1:5000/login`，登陆后即可进入主页

## 配置方法
在`config.py`中的`server_ip`和`cport`字段设置自己的服务器和端口