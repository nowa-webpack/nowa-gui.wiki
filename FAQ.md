## NOWA 找不到命令 或 乱码

此为NOWAGUI安装 nowa 命令时出现问题。
请尝试
> * 点击NOWA-GUI左下角小齿轮。
> * 在打开的设置面板中点击重置
> * 等待 30s 至 1min
> * 关闭NOWA-GUI并重新打开。
> * 等待重新安装。
> * 重试之前的操作，例如启动/编译


## NOWA 报错 Can't find module xxxx

首先确认此模块是否是你自己在项目中引入的。
如果是。请尝试
> * 删除 `node_modules`
> * 在项目目录中使用命令 `npm i --registry=https://registry.npm.taobao.org` 重新安装
> * 重试之前的操作，例如启动/编译

如果否。
例如报错为`webpack` `babel` `less`
请参考 NOWA 找不到命令 进行解决
