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

## Step3 制作安装包

进入Publish阶段，很多步骤都需要使用私钥。因此可能不适合在GitAction中运行。
目前的git repo中会包含这一步的所有脚本，但不会包含私钥。

### pack_pkg 的流程总览 
- 通过指定的build version得到所有的 rootfs artifact ({os}-{arch}-{version})，
- 从rootfs/bin 中提取出bin目录下的各个pkg的原始文件
- 对pkg的meta信息进行必要的处理
- 构建正式的buckyos pkg, 包括打包和签名，放入/opt/buckyosci/pack_pkgs/$version目录
- 集成预装dapp: 从dapp的构建目录将已经完成构建的dapp pkg,放入/opt/buckyosci/pack_pkgs/$version目录 (dapp可以独立发布）
- 从buckyos.ai官方 repo下载meta_db,并将签名后的所有pkg_meta信息插入meta_db,将修改后的meta_db放入/opt/buckyosci/pack_pkgs/$version根目录
- 基于$version_buckyos_pkgs_result, 构建各个平台的标准安装包。此时这些标准安装包里携带了比外网环境版本更新的pkg
- 所有平台的安装包构建，都共享一个相同的prepare_rootfs流程。该流程会在tmp目录下创建即将构建的安装包里的主要文件内容

### 制作标准安装包 (make_official_deb.py)

标准安装包依赖一个固定的，收集了已打包pkg的目录(/opt/buckyosci/pack_pkgs/$version)

本步骤与上传步骤相互独立
由于安装包是平台相关的，在以下三个平台上
- x64_64 windows：打出x86_64的安装包 （包括aarch64?）
- x86_64 linux：打出x86_64和aarch64的deb
- aarch64 macos: 打出aarch64和x86_64的dmg

执行以下步骤：
1. 下载($version_buckyos_pkgs_result)
2. 构造正确的 /bin 目录，只安装node_daemon和buckycli两个pkg
3. 构造正确的meta_db（从/opt/buckyosci/pack_pkgs/$version复制）
4. 根据本平台需要，将预装pkg对应的t文件，使用buckycli create_chunk命令塞入安装包的ndn目录（如果是制作在线安装包可以跳过该步骤已减少体积）
5. 预装pkg对应的文件主要有两个来源:/opt/buckyosci/pack_pkgs/$version,以及相关dapp的github release link
5. 调用各个平台的安装包制作工具，制作对应的安装包


## Step4 Publish (激活自动升级)
- 标准安装包的灰度测试通过后，将/opt/buckyosci/pack_pkgs/$version里的pkgs发布到buckyos官方 repo，并触发nightly-channel的自动更新
- 在发布到buckyos 官方 repo之前，还要确认是否需要更新正式环境的SN和buckyos官方 zone
- 注意publish过程有两部，第一步是upload所有的pkg(包括pkg_meta和pkg chunk),第二步是将所有已经upload的pkg，合并到buckyos.ai的meta_index_db中
- 使用 `buckycli --pub_pkg $packed_dir` 发布pkg(会发布目录下的所有pkg)，此时发布的pkg会保存进入待发布列表
- 使用 `buckycli --pub_index` 让新的meta_index_db生效，会包含所有的待发布的的pkg meta


