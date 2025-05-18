## Env是什么？

根据PackageEnv的实现，一个有pkg.cfg.json配置的文件夹就是Env

### Env的可配置项有哪些
根据pkg.cfg.json的配置项：
- enable_link: 是否开启链接模式
- enable_strict_mode: 严格模式？这是什么意思？
- parent：父Env的路径。这个父Env的概念是什么？路径是否可以是相对路径？
- ready_only: 是否应该是read_only？
- prefix：在创建安装包时写入，一个{channel}-{os_name}-{arch}的三元组。用于拼接正式发布的package。本地测试时不需要

### Env的默认位置
在一个标准的rootfs中，默认的env应该在什么位置？
- rootfs/bin, 或
- rootfs/local/node_daemon/root_pkg_env, 这个是pkg.env.cfg的默认值

如果是前者，那后者的路径起到什么作用？
如果是后者，那如何在rootfs/bin中找到正确的package并执行？

## Pkg的安装
一个已发布的pkg由：
- 对应平台的package，本质上是一个tar.gz包
- 对应平台的package meta info，info中包括package的hash值
- 对package meta info的签名
组成

一个在本地打包完毕，未上传的pkg只有前两项

### pkg安装到本地
pkg应该被安装到默认env，并创建符号链接到rootfs/bin

目前代码存在的问题：
pkg的实际安装路径为{env}/pkgs/pkg_nameA/$meta_obj_id，$meta_obj_id中包括":"，而windows系统不支持在路径中使用":"