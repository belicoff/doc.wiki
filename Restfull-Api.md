# 一、安装json-server
```
1、首先要安装node.js
2、npm install -g json-server
```
# 二、初始化package.json文件
```
1、创建目录jsonserver并cd到目录下
2、nmp init
```
# 三、安装JSON-SERVER模块
```
npm install json-server --save
```
# 四、启动
```
1、修改package.json =》scripts=》"json:server": "json-server --watch db.json"
2、创建db.json
{
    "users": [
        {"name":"miss zhao",   "phone":"88888888",  "email":"88888888@qq.com", "companyId":1},
        {"name":"miss zhao",   "phone":"666666",  "email":"666666@qq.com", "companyId":1}
    ],
    "companies":[
        {"id":1,    "name":"神秘组织"}
    ]
}
npm run json:server
```