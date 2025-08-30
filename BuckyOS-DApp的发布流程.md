## 流程简介
1. dapp完成构建
2. 使用buckycli工具打包
3. 作者发布到自己的Repo
4. 如果是非官方应用(作者不是buckyos.ai),则还需要按流程将打包后的pkg_meta.jwt提交给buckyos.ai repo service并等待审核

## 构建
- 构建linux-amd64和linux-aarch64两个平台的docker镜像。
- 如果是sytem-app,还需要构建所有平台的可执行文件

## 打包（pack_pkgs)
- buckyos-filebrowser工程里提供了一个公共的build_dapp脚本，可做参考
- 将编译结果按平台放入不同的目录，并在目录中放入正确的pkg_meta.json
- 调用buckycli工具进行打包，打包结果会放入pkg_out目录, 如果dapp是默认dapp,那么buckyos 的安装包制作会依赖该目录

## 发布
- 调用`buckycli --pub_app $pkg_out`，将pkg_out目录下的所有pkg都立刻发布到自己的repo
- 和buckyos的发布不同，上述命令同时爆包含了Pkg构造和index发布