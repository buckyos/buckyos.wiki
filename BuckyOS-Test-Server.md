[BuckyOS Test Server](https://github.com/buckyos/buckyos-test-server)是供CI/CD使用的中心化服务器

当前托管在buckyos.ai下，通过buckyos.ai/version/访问

存储以下信息：

字段|类型|作用
---|---|---
version|string|形如x.y.z+buildyymmdd的semver式版本号
os|string|"windows", "linux", "apple"
arch|string|"amd64", "arm64"
tested|integer|标志是否测试通过
published|integer|表示是否上传到buckyos的官方repo仓库
packed|integer|表示是否打成安装包
url|string|记录artifacts的url。该url当前有90天的有效期
commit|string|记录版本对应的commit sha

*integer类型的标志位，0表示未设置，-1表示操作失败。1表示操作成功

test server的查询是公开的，写入则需要预分配的身份私钥

x.y.z+buildyymmdd形式的版本号，意味着一天只能有一个版本最终留存。一天多次编译的情况下，后编译的会覆盖旧的数据。tested/published/packed标志会被清空

commit当前被自动Build Action用来判定是否要触发当天的自动编译