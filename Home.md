Welcome to the iflux wiki!

iflux的一般的项目结构：
```javascript

λ hello-iflux  tree -L 5
.
├── assets
│   └── apps
│       ├── user-info
│       └── user-list
│           ├── app.js
│           ├── components
│           ├── const.js
│           ├── store.js
│           └── webapi.js
├── build     
├── dist
├── node_modules
├── package.json
├── webpack.config.js
├── webpack.production.js
└── webpack.test.js

8 directories, 8 files
```
* assets 放置打包前的js源码
apps 我们将每个页面抽象为一个单app应用
user—list 用户列表app
app.js
user-info 用户信息app

