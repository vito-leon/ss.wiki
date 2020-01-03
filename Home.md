获取VPS信息
确保你已经成功付款之后
打开：https://bwh88.net/clientarea.php?action=products
选择 KiwiVM Control Panel
如果出现以下界面，稍等一会，等待资源分配即可。

Task in progress
等待两三分钟，刷新一下。
这是已经在运行的界面，请记下 IP address 然后点击 stop

停止VPS
当出现：Great Success! Virtual server will stop in a few seconds. 相关提示
证明 VPS 已经停止了，我们需要重装一个系统。点击左边的 Install new OS
之后选择 debian-9-x86_64
再勾上：I agree that all existing data on my VPS will be lost.
然后点击 Reload

Install new OS
当点击 Reload 之后，稍等片刻将会出现下图所示的界面，
请务必记下： You will need a new root password to access your VPS：xxxx
还有：New SSH Port:
一个是root密码，一个是SSH端口

Reload
OK，这时我们已经获取到VPS的信息了。

安装 Xshell
Xshell 是一个易用的 SSH 客户端，要登录 VPS，当然需要 SSH 客户端

Xshell 下载链接点我

这是一个绿色版本的 Xshell ，打开链接后，就点击 下载，下载好了之后，就双击打开，然后点击 浏览... 可以选择解压的路径，比如说 D 盘，之后再选择 解压 即可。

解压 Xshell
然后在解压的目录找到 Xshell+Xftp 绿色版本 文件夹，打开它，之后找到 !安装.bat 并且右键选择 以管理员身份运行，安装完成后会有一个提示窗口，关闭即可。这样来就安装好了 Xshell

安装 Xshell
登录VPS
在桌面找到 Xshell ，打开它，新建一个会话。

新建会话
主机写上你的 VPS IP 地址，端口写上 SSH 端口。

new
之后点击 用户身份验证，用户名：root，密码：你的 root 密码。然后点击确定

user-and-passwd
之后选择连接。

连接
然后会提示SSH安全警告，选择，接受并保存。

SSH 安全警告
这是登录成功后的界面

登陆成功
OK，搞定了登录那么就可以开始安装 Shadowsocks 了。

安装Shadowsocks
输入下面的命令并回车，开始安装 Shadowsocks

bash <(curl -s -L https://git.io/ss.sh)
提示：你可以复制安装命令，然后在 Xshell 5 界面按一下 鼠标滚轮键或者按 Shift+Insert 即可粘贴，不能按 Ctrl+V 的。。。

如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl
ubuntu/debian 系统安装 Curl 方法: apt-get update -y && apt-get install curl -y
centos 系统安装 Curl 方法: yum update -y && yum install curl -y
安装好 curl 之后就能安装脚本了

在你正确输入上面的安装命令之后，便会显示下图的界面
先选择安装，即是输入 1 ，然后你需要配置一下 Shadowsocks，端口，密码，协议

配置 Shadowsocks
备注：协议建议使用默认的，也就是 chacha20-ietf-poly1305，端口或者密码的话，随便你喜欢咯。
如果没有什么问题，按回车键继续
之后等待安装完成，一般来说，大概需要一分钟左右即可。

Shadowsocks安装完成
当出现下图所示证明 Shadowsocks 已经安装完成，你可以尝试使用客户端去连接一下是否可用了。

Shadowsocks 配置信息
Shadowsocks 管理面板
为了方便你管理 Shadowsocks，此脚本有一个管理面板，输入 ss 即可查看

Shadowsocks 管理面板
快速管理
ss menu 管理 Shadowsocks (同等于直接输入 ss)

ss info 查看 Shadowsocks 配置信息

ss config 更改 Shadowsocks 配置

ss qr 生成 Shadowsocks 配置二维码链接

ss status 查看 Shadowsocks 运行状态

ss start 启动 Shadowsocks

ss stop 停止 Shadowsocks

ss restart 重启 Shadowsocks

ss update 更新 Shadowsocks

ss update.sh 更新 Shadowsocks 管理脚本

ss uninstall 卸载 Shadowsocks

优化 Shadowsocks 速度
此脚本会自动开启 BBR 优化。如果你是使用 Debian9 系统，或者系统内核支持开启 BBR 优化的话。
当然，你可以使用 BBR 魔改版本或者 锐速 等方式去优化。

卸载 Shadowsocks
如果你需要卸载 Shadowsocks。
使用命令：ss uninstall，然后输入 y 即可。

更新 Shadowsocks
如果你需要更新 Shadowsocks 服务器端，使用命令：ss update，脚本便会更新 Shadowsocks 版本。

结束
一键安装脚本说明： Shadowsocks-Go 一键安装脚本 & 管理脚本

分享
如果这篇文章对你帮助的话，记得分享给你的小伙伴们哦。

提示
由于使用了 chacha20-ietf-poly1305 加密算法，如果你的客户端没有这个加密算法选择的话，那么你就应该更新 Shadowsocks 客户端啦。
Shadowsocks 客户端下载：https://shadowsocks.org/en/download/clients.html
加密算法相关：https://shadowsocks.org/en/spec/AEAD-Ciphers.html

其他
请勿违反国家法律法规，否则后果自负！
由于已经多次对文章内容修正和更新，你的实际操作可能会和截图有少许不同，但不会影响你对这个教程的理解。