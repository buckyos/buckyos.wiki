## Env是什么？

根据PackageEnv的实现，一个有pkg.cfg.json配置的文件夹就是Env

### Env的可配置项有哪些
根据pkg.cfg.json的配置项：
- enable_link: 是否开启链接模式
- enable_strict_mode: 严格模式？这是什么意思？ 非严格模式就是开发模式。开发模式直接拼路径加载包
- parent：父Env的路径。这个父Env的概念是什么？路径是否可以是相对路径？。 目前是绝对路径，父Env是为了节约存储空间，从使用实践来看，index-db通常只保存在父env中，而pkg安装在子env中。这样只要父env的pkg-index-db更新了，所有的子env的pkg-index-db都更新了
- ready_only: 是否应该是read_only？ read-only .... 
- prefix：在创建安装包时写入，一个{channel}-{os_name}-{arch}的三元组。用于拼接正式发布的package。本地测试时不需要. 
prefix的意义是，当用户加载无prefix的pkg时，会先拼接prefix得到完整的pkg-name再加载
prefix总是生效的，pkg.cfg.json不存在时，prefix有系统相关的默认值。

### Env的默认位置
在一个标准的rootfs中，默认的env应该在什么位置？
- rootfs/bin, （子env)
- rootfs/local/node_daemon/root_pkg_env, 这个是pkg.env.cfg的默认值 (这个是所有的其他env的父env)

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

我们没有默认env的概念，是pkg-index-db只放在父env


目前代码存在的问题：
pkg的实际安装路径为{env}/pkgs/pkg_nameA/$meta_obj_id，$meta_obj_id中包括":"，而windows系统不支持在路径中使用":"
https://github.com/buckyos/buckyos/issues/100