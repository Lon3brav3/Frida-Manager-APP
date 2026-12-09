方式 A：TrollStore（推荐，若系统版本支持）
把 FridaManager.tipa 分享给 TrollStore 安装。TrollStore 会保留 IPA 内的 entitlements。
支持范围以 TrollStore 官方为准：iOS 14.0 beta 2–16.6.1、16.7 RC、17.0。
方式 B：越狱设备放入 /Applications
# rootless
scp -r build/Build/Products/Release-iphoneos/FridaManager.app root@<device>:/var/jb/Applications/
ssh root@<device> "uicache -a"

# rootful
scp -r build/Build/Products/Release-iphoneos/FridaManager.app root@<device>:/Applications/
ssh root@<device> "uicache -a"
注意：必须先 ldid 签名，且不要再用普通开发者证书重签，否则 entitlements 会丢失。
方式 C：自己打成 deb
如果熟悉 Theos / dpkg-deb，可以把 .app 放进 Applications/，Depends: firmware (>= 15.0), dpkg，并用 postinst 执行 uicache -a。本项目不附带 deb 打包脚本，避免 rootless/rootful 布局差异造成误导。
每台设备都要做一次：安装控制守护进程
FridaManager.tipa 可以重复用在多台设备上，不需要重新编译。但守护进程是每台设备各自一份，必须单独安装一次。
前提：设备已越狱（RootHide / Dopamine / palera1n 均可）。非越狱设备可以装 App，但无法启停服务。
1. 安装 App（方式 A / B 任选）
2. 安装守护进程：打开 NewTerm，su 输入 root 密码，然后一行：
sh $(ls -d /var/containers/Bundle/Application/*/FridaManager.app | head -1)/install-daemon.sh
如果 App 装在 /Applications：
sh /Applications/FridaManager.app/install-daemon.sh
脚本会自己找 .app、复制 fmdaemon 与 plist、修权限、bootout 旧 job 再 bootstrap，两个 domain 都会试。成功输出：
App: /var/containers/Bundle/Application/<UUID>/FridaManager.app
==> 复制文件
==> 修正权限
==> 重启守护进程
==> 已启动（user/501）
3. 验证
launchctl print user/501/com.example.fridamanager.daemon | head -8
tail -5 /var/log/fmdaemon.log     # 应包含 listening on 127.0.0.1:27043
然后打开 App，详情页「诊断 → 控制通道」应显示 fmdaemon 已连接，首页按钮变成「启动 / 停止服务」。
注意事项
项
说明
架构
fmdaemon 编译为 arm64，arm64 / arm64e 设备通用
端口
只监听 127.0.0.1:27043，不对外；请求需带共享 token
重复安装
脚本可反复执行，会先 bootout 再 bootstrap
卸载
launchctl bootout user/501/com.example.fridamanager.daemon; rm -f /usr/local/bin/fmdaemon /Library/FridaManager/fmdaemon /Library/LaunchDaemons/re.fm.daemon.plist
普通 rootless
路径由 systemhook 重定向，脚本同样适用；此时 /usr/bin/launchctl 可见，守护进程会优先用它
8. 使用
1. 打开 App，首页会显示越狱环境、Root 状态、当前 Server 路径。
2. 首次使用进入「下载」，选择一个 Frida 版本安装；安装完成后 Frida 的 extrainst_ 通常会自动加载 LaunchDaemon 并启动服务。
3. 回首页点「启动服务 / 停止服务」。默认使用系统 LaunchDaemon；修改端口、开启局域网或填写额外参数后，会改为独立进程启动。
4. 「当前 Server」一行可进入详情页：查看二进制 / agent / plist 路径、修改端口与参数、卸载。
5. 右上角日志按钮可查看 App 操作日志与 frida-server 输出。
默认监听 127.0.0.1:27042，适合 USB / 本机转发。开启「允许局域网访问」会绑定 0.0.0.0，请只在可信网络使用。