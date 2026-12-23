---
title: npm
date: 2022-01-29 10:01:00
categories:
- 工程化
tags:
- npm
- Node.js
- 前端工程化
---
### NPM Node Package Manager，包管理和分发工具，方便开发者下载、安装、上传以及管理已经安装的包。
> 使用 npm 来管理的 javascript 项目一般都有一个package.json文件。它定义了这个项目所依赖的各种包，以及项目的配置信息（比如名称、版本、依赖等元数据）。


#### npm init
> 初始化新的package.json文件

#### npm install[npm i] 
> 安装包
- npm install name          //默认最新版本
- npm install name  -S        //[-S: dependencies,-D: devDependencies,-O: optionalDependencies]

- npm install name@version  //完全匹配大版本.次要版本.小版本
- npm install name~version  //~1.2.3 ==> 匹配1.2.x 小版本
- npm install name^version  //^1.2.3 ==> 匹配1.x.x 大版本
- npm install name@1.2.x    //匹配1.2.x
- npm install name* 或 ""   //任意版本
- npm install name@tag   //[tag: latest, next] 

#### npm uninstall
> 卸载包
- npm uninstall vuex
- npm uninstall vuex --save
- npm uninstall vuex --save-dev
- npm uninstall vuex --save-optional

#### npm update
> 更新包
> 如 ["1.2.2","1.2.1","1.2.0","1.1.2","1.1.1","1.0.0","0.4.1","0.4.0","0.2.0"]
> package.json文件 
> "dep1": "^1.1.1"   update到 1.2.2
> "dep1": "~1.1.1"   update到 1.1.2
> "dep1": "^0.2.0"   仍安装0.2.0
#### npm run [script]
> 执行脚本命令

#### 常用指令简写 [直接执行scripts对应脚本]
- npm start 
- npm stop
- npm test
> 前后置钩子：
> npm test执行顺序: pretest-test-posttest

#### 查看包版本
- npm view jquery version  [当前最新]
- npm view jquery versions [发布的所有版本]
- npm info jquery [包信息]

### 删除前端项目中node_modules目录
> npm install rimraf -g
> rimraf node_modules    


### unpkg
内容源自 npm 的全球快速 CDN，提供包的文件访问服务   
 

## 公司内部 UNPKG:
1.公司私服npm不保证生产可用。一般需要用到对象存储oss存放npm包，提供可靠的文件访问服务。
2.对unpkg服务二次开发：根据请求到不同的oss服务中获取npm包资源。
3.使用CDN加速公司UNPKG服务，在靠近用户的边缘节点提供缓存服务。






