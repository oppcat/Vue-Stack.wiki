Welcome to the Vue-Stack wiki!

vue.js 是一个构建数据驱动的web界面框架

在原生的框架中 html + css + javascript 
界面的数据更改通过dom结构的修改来完成界面的更改。但通过原始dom结构的修改非常的耗费时间且不容易操作。
我们想如果能设计出一套框架能够让开发者只关注数据的修改。用javascript的数据变化来驱动UI状态。同样通过
页面状态的驱动也可以反向自动作用javascript的data {};

     [dom]view       viewModel      model  [plain javascript Objects]
                       Dom listeners  ----->
            <-----------Data Bindings

                         vue
dom model
var vm = new Vue({
    el:'#domSpecific',
    data : function(){
        return {
            a: 'val1',
            b: 1
        }
    },
    method:{

    },
    //vue hooks
    created: function() {

    },
    }
)
此时vue具备了 viewModel

vue的一些指令
v-text
v-html
v-if
v-show
v-for
v-on
https://vuefe.cn/api/#指令

vue具备了这些功能就可以结合 html + css 配合使用了。
常规的web页面需要打包，压缩静态资源 （gulp），存储数据（localStorage|| sessionStorage），
业务操作需要使用locaion跳转等等，值得庆幸的是我们这里提供了vue js的技术栈
通常可以概括如下

vue.js 技术栈

vue.js vue-cli vue-router vuex ES6
NPM webpack Babel

vue.js技术栈
我们可以在一个html中直接引用vue.js来写vue代码，但这样的方式并不常用。每个都需要vue的声明非常不利于维护。所以我们需要使用vue的提供的技术栈来构建vue项目。
vue.js 
vue-cli vue的脚手架，用于自动生成vue项目及文件
vue-router vue提供的前端路由工具，实现路由控制，局部刷新，按需加载，构建单页面应用，实现前后端分离。
 vuex vue的状态管理器
 ES6 javascript的新版本，ECMASCript6的简称。利用es6可以简化js代码。同时利用其提供的强大功能处理js
NPM node js的包管理工具
webpack  一款强大的打包工具，可以将我们的前端文件打包至jsz中，并通过vue-loader等加载器实现语法转化和加载
Babel  一款将ES6代码转化为ES5代码的插件

