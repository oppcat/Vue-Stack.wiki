<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id ="app">
    <tag></tag>
</div>
<div>
    this is the test <html>
    </html>
</div>
<script>
    Vue.component('tag', {
        template: `<div> one component rule all other</div><div>second</div>`
    })
    new Vue({
        el: '#app'
    });
</script>

<!-- <html>

<head>
    <script src="https://unpkg.com/vue/dist/vue.js"></script>
</head>

<body>
    <div id="app">
        <div> one component rule all other</div>
    </div>
    <script>
        Vue.component('tag', {
            template: `<div> one component rule all other`
        })
        new Vue({
            el: '#app'
        });
    </script>
</body>

</html> -->

vue的好处完全呈现出来了，可以看到 通过引入vue包，简单的编写 dom【id】 在script中执行挂在操作，vue会自动转换极简化的
html to hole html。因为我们在html中直接使用vue.js。并且可以看出vue做了容错处理template只会取tree[0],作为模板的内容。


