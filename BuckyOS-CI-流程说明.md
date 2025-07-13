## CI 目标 
自动构建（版本号为 {主版本号}-build250326，后面是6位日期YYMMDD） -> 自动测试通过 -> CI完成。
如果没有手工干预，每天北京时间0点会发布上一个未发布的包到nightly-channel，订阅该channel的用户会得到新版本更新。

## 目标平台
pkg(package的缩写）特指buckyos体系里的PackageSystem体系下的pkg. buckyos定义了通过 pkg/pkg-index-db/pkg-repo-server/pkg-source-server 等基础设施，用来更好的实现在zone环境下（覆盖多个node）实现统一的组件的安装和升级。

### pkg 目标平台
- x86_64 windows
- aarch64 windows
- x86_64 linux(musl)
- aarch64 linux(gnu)
- x86_64 macos
- aarch64 macos

### Installer 目标平台
- x86_64 windows(Inno)
- x86_64 linux(deb)
- aarch64 linux(deb)
- x86_64 macos(dmg)
- aarch64 macos(dmg)


由于inno和nsis都不支持aarch64平台，考虑使用msi作为windows安装包

`GPT推荐了 微软的官方WiX Toolset来制作安装包`，我们的安装包的UI不会很复杂，就是几个选项。配置复杂度放到我们自己的初始化向导里。

目前使用whitebox packaging制作dmg安装包，但还没有支持的action，考虑自制action或换用其他的dmg制作工具

## Step1 Build
以下步骤除非特别标注，都会在github action容器内进行
### 编译 (build)
在以下平台上进行编译：
- x86_64 windows: 交叉编译aarch64 windows
- x86_64 linux：交叉编译aarch64 windows
- aarch64 macos: 交叉编译x86_64 macos

编译完成后得到rootfs,rootfs结构与开发时使用 script/build.py得到的rootfs结构相同。
将rootfs打包后，提交{os}-{arch}-{version}的artifact，共6个

### 单元测试 (cargo test)
在执行scripty/build.py前，会先执行cargo test -- --test-threads=1, 以对最新代码进行单元测试。
注意单元测试不依赖任何“外部的zone"(旧版本的buckyos组件)。

### 制作测试安装包 (make_deb.py,make_msi.py, make_dmg.py)
测试安装包与标准安装包的区别在于
- 测试安装包定义为快速进行开发阶段的安装测试，不应用于任何正式环境
- 测试安装包的制作过程中不进行任何数字签名，因此不依赖任何私钥。
- 测试安装包原则上是对rootfs的简单打包，安装后以dev模式运行，不支持自动升级
- 测试安装包可能不会处理覆盖安装的问题

build后运行make_deb.py就可以得到一个测试安装包

## Step2 Test

`在标准分布式测试环境完成所有自动化测试`

标准分布式测试环境构造了本机+3个虚拟机的典型分布式环境（该环境也在开发阶段呗广泛使用），随后在该环境运行一系列标准测试。
该步骤的基本流程

```python
def run_all_test():
  clean and create_vm()
  push_rootfs_to_all_vm()
  push_config_file_to_vm()
  create_check_point()
  for case in test_cases:
    run_sn()
    run_buckyos_on_all_vm()
    run_test_case(case)
    restore_to_check_point()
```
由于目前标准分布式环境基于multipass构建，因此我们暂时只支持linux-x86平台
TODO: 能否在GitAction里完成上述流程?

## Step3 Publish

进入Publish阶段，很多步骤都需要使用私钥。因此可能不适合在GitAction中运行。
目前的git repo中会包含这一步的所有脚本，但不会包含私钥。

### Publish的流程总览
- 通过指定的build version得到所有的 rootfs artifact ({os}-{arch}-{version})
- 从rootfs/bin 中提取出pkg原始文件，并且平铺到一个目录中 ($version_buckyos_pkgs),改目录下的文件夹看起来类似 nightly-linux-x86-node_daemon
- 对pkg的meta信息进行必要的处理
- 构建正式的buckyos pkg, 包括打包和签名，放入 $version_buckyos_pkgs_result目录
- 基于正式的buckyos pkg, 构建各个平台的标准安装包。此时这些标准安装包里携带了比外网环境版本更新的pkg
- 标准安装包的灰度测试通过后，将$version_buckyos_pkgs_result里的pkgs发布到buckyos官方 repo
- 在发布到buckyos 官方 repo之前，还要确认是否需要更新正式环境的SN和buckyos官方 zone


### 制作安装包

制作安装包依赖一个固定的，收集了所有服务的已打包pkg的目录(rootfs with pkg?)

本步骤与上传步骤相互独立
由于安装包是平台相关的，在以下三个平台上
- x64_64 windows：打出x86_64的安装包 （包括aarch64?）
- x86_64 linux：打出x86_64和aarch64的deb
- aarch64 macos: 打出aarch64和x86_64的dmg
执行以下步骤：
1. 下载{os}-{arch}-{version}的artifact
2. 从OOD上下载当前最新的meta db文件到本地
3. 从OOD上下载对应平台的bucky-cli工具（这个rootfs里有，按道理是兼容的）
4. 添加当前编译出的最新pkg的pkg_meta到本地的meta db
5. 构造正确的 /bin 目录，要用bucky-cli工具基于已经添加信息的meta-db进行本地安装 （此时得到了目标rootfs）
6. 调用各个平台的安装包制作工具，制作对应的安装包

### 上传
此处使用buckyos.ai的身份，将编译后的二进制分别打成buckyos pkg，上传到buckyos.ai的OOD上 (问题：打包的过程不应该自动上传，而是在CI测试通过后走自动发布到nightly的逻辑）

在6个构建容器上，执行以下步骤：
1. 下载{os}-{arch}-{version}的artifact
2. 从OOD上下载与OOD版本一致的linux-amd64-bucky-cli工具
3. 准备好buckyos.ai的身份
4. 根据新的version，准备好对应包的pkg_meta.json文件
5. 调用buckycli pack_pkg命令，打包app
~~6. 调用buckycli pub_pkg命令，上传app到OOD~~

### 发布到nightly-channel
1. 更新安装包到buckyos.ai ood的/opt/www 目录
2. 基于待发布版本的rootfs with pkg 目录 ，发布所有的pkg到buckyos.ai's repo-server
3. 发布后进行必要的测试。要注意的是考虑到循环依赖问题，buckyos.ai的repo-server不使用自动更新，如果有需要应手动更新相关服务的版本。


