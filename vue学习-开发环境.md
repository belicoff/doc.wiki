# 一、开发工具
```
1 下载visual studio code
2 优化的使用vscode开发vue
2.1 要支持 vue 文件的基本语法高亮
安装完 vetur 后还需要加上这样一段配置下：
"emmet.syntaxProfiles": {
  "vue-html": "html",
  "vue": "html"
}
2.2 要支持 vue 文件的 ESLint
首先，需要全局的 ESLint , 如果没有安装可以使用 npm install -g eslint 来安装。
其次，vue文件是类 HTML 的文件，为了支持对 vue 文件的 ESLint ，需要 eslint-plugin-html 这个插件。可以使用 npm install -g eslint-plugin-html 来安装
接着，安装了 HTML 插件后，还需要在 vscode 中配置下 ESLint：
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        "html",
        "vue"
    ],
    "eslint.options": {
        "plugins": ["html"]
    },
最后，别忘了在项目根目录下创建 .eslintrc.json , 如果还没创建，还可以使用下面快捷命令来创建：
```