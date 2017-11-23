<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <tag></tag>
</div>
<script>
    var tag = {
        template: `<div>this is componment</div>`
    }
    new Vue({
        el: '#app',
        components: { tag }
    });
</script>


我们注意到 <tag>是HTML本身不具备的标签，现在由Vue的组件引入，因此被称为自定义标签。

这些自定义标签背后常常是标签，脚本，css的集合体。它的内部可以非常复杂。通过这个例子可以看出来组件
技术带来的抽象价值已经展现出来了一角。

注册和引用
