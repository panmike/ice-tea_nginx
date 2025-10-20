# 自签名证书（让浏览器支持 https://api.bngj2025.com）
OpenSSL 需要先安装
安装到最后不用 选什么 “add library”
然后在环境变量添加 D:\Program Files\OpenSSL-Win64\bin

# 生成证书
mkdir -p ~/nginx/ssl
cd ~/nginx/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout api.bngj2025.com.key -out api.bngj2025.com.crt
### 填写信息时，Common Name 一定要写：api.bngj2025.com

# C:\Windows\System32\drivers\etc\hosts 添加
127.0.0.1 api.bngj2025.com

Nginx也需要添加到环境变量里

# Nginx 的常用命令包括启动、停止、重启服务，以及检查配置文件的正确性等操作。
# 启动 Nginx
# 启动命令:
start nginx
nginx
# 该命令会启动 Nginx 服务，默认情况下会读取 /etc/nginx/nginx.conf 配置文件。 
停止 Nginx
# 快速停止:
nginx -s stop
# 该命令会立即停止 Nginx 服务。
# 优雅停止:
nginx -s quit
# 该命令会等待所有请求结束后再关闭 Nginx。 
# 重启命令:
nginx -s reload
# 测试配置:
nginx -t
# 查看当前运行状态:
ps aux | grep nginx
该命令会列出所有 Nginx 相关的进程信息，包括主进程和工作进程。 

这些命令可以帮助用户有效地管理和操作 Nginx 服务，确保其正常运行。

C:\Windows\System32\drivers\etc\hosts

# HSTS：HSTS 是 HTTP 严格传输安全（HTTP Strict Transport Security） 的缩写。 这是一种网站用来声明他们只能使用安全连接（HTTPS）访问的方法。 如果一个网站声明了 HSTS 策略，浏览器必须拒绝所有的 HTTP 连接并阻止用户接受不安全的 SSL 证书。 目前大多数主流浏览器都支持 HSTS (只有一些移动浏览器无法使用它)。
 [如何解决](https://blog.csdn.net/sunyctf/article/details/128683528)
调整键盘为英文输入状态，点击页面内的刷新按钮，刷新一下页面，然后用鼠标点击一下当前页面任意位置，紧接着在当前页面使用键盘直接输入：thisisunsafe 即可（不是在地址栏输入，就直接敲键盘就行了）。按完上面的按键，页面会自动刷新，然后就可以正常访问了。