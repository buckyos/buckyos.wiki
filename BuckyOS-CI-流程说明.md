## 目标平台
### Package目标平台
- x86_64 windows
- aarch64 windows
- x86_64 linux(musl)
- aarch64 linux(gnu)
- x86_64 macos
- aarch64 macos

### Installer目标平台
- x86_64 windows(Inno)
- x86_64 linux(deb)
- aarch64 linux(deb)
- x86_64 macos(dmg)
- aarch64 macos(dmg)


由于inno和nsis都不支持aarch64平台，考虑使用msi作为windows安装包
GPT推荐了 微软的官方WiX Toolset来制作安装包，我们的安装包的UI不会很复杂，就是几个选项。配置复杂度放到我们自己的初始化向导里。
目前使用whitebox packaging制作dmg安装包，但还没有支持的action，考虑自制action或换用其他的dmg制作工具
## CI整体步骤
以下步骤除非特别标注，都会在github action容器内进行
### 编译
在以下平台上进行编译：
- x64_64 windows: 交叉编译aarch64 windows
- x86_64 linux：交叉编译aarch64 windows
- aarch64 macos: 交叉编译x86_64 macos

编译完成后提交{os}-{arch}-{version}的artifact，共6个
### 上传
此处使用buckyos.ai的身份，将编译后的二进制分别打成buckyos package，上传到buckyos.ai的OOD上

在6个x86_64 linux容器上，执行以下步骤：
1. 下载{os}-{arch}-{version}的artifact
2. 从OOD上下载与OOD版本一致的linux-amd64-bucky-cli工具
3. 准备好buckyos.ai的身份
4. 根据新的version，准备好对应包的pkg_meta.json文件
5. 调用buckycli pack_pkg命令，打包app
6. 调用buckycli pub_pkg命令，上传app到OOD

### 制作安装包
本步骤与上传步骤相互独立
由于安装包是平台相关的，在以下三个平台上
- x64_64 windows：打出x86_64的安装包
- x86_64 linux：打出x86_64和aarch64的deb
- aarch64 macos: 打出aarch64和x86_64的dmg
执行以下步骤：
1. 下载{os}-{arch}-{version}的artifact
2. 从OOD上下载当前最新的meta db文件到本地
3. 从OOD上下载对应平台的bucky-cli工具
4. "安装"当前编译出的最新app版本到本地的meta db文件内
5. 调用各个平台的安装包制作工具，制作对应的安装包