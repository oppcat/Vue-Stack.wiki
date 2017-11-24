<!-- 内容分发
可以利用组件，把较大的HTML分解为一个个组件。比如常见的论坛首页的HTML可能是这样的：
<div class="wrapper">
    <div class="navigator">navigatior ..</div>
    <div class="content">
        <div class="topics">topics</div>
        <div class=userinfo"">userinfo</div>
    </div>
</div>

所有的内容全部呈现在一个HTML中，可以想见此文件巨大，并且还会随着需求的增长。如果使用组件可以拆分为：
<wrapper>
    <navigator></navigator>
    <content1>
        <topics></topics>
        <userinfo></userinfo>
    </content1>
</wrapper>
本来嵌入div的内容

var topics = {
    template : `<div class="topics">topics</div>`
} -->
<!-- <script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <wrapper>
        <navi></navi>
        <content1>
            <topics></topics>
            <userinfo></userinfo>
        </content1>
    </wrapper>
</div>
<script>
    Vue.component('topics', {
        template: `<div class="topics">topics ...</div>`
    })
    Vue.component('userinfo', {
        template: `<div class="userinfo">userinfo ...</div>`
    })
    Vue.component('content1', {
        template: `<div class="content"><slot></slot></div>`,
    })
    Vue.component('navi', {
        template: `<div class="navigator">navigator ...</div>`
    })
    Vue.component('wrapper', {
        template: `<div class="wrapper"><slot></slot></div>`,
    })
    new Vue({
        el: "#app"
    });
</script>

组件之间的结构关系，如果用人为的组件相互依赖来完成。这样耦合非常严重，组件及为一个个轮子，我们
需要的是在使用的地方拼装轮子，轮子轮子之间会留有插槽来完成轮子件的位置组合。在vue中solt可以满足我们
的预期。
<solt></solt> 
表示把使用此自定义组件内的内容全部抓过来，放置到solt位置。
也可以理解solt为父组件内的内容传递到了子组件中。
通过solt，一步一步还原出HTML。这个技术叫做内容分发。solt是插槽，是内容分发。

如果
<slot>标签中本身是有内容的，那么这些内容如何和插入的内容合并呢？这些本有的内容被视为备用内容。也就是说，如果父组件内元素为空，备用内容会保留，否则就会被丢弃。
如果父组件的内容为空内容会被保留。

q。请举例说明插槽的使用模式

E1:
//child component comps1
var comps1 = {
    template:`<div class="child"><solt></solt></div>`
}

//super Component
<div class="super">
    <comps1><p>this is content</p></comps1>
</div>

// do render
<div class="super">
    <div class="child">
        <p>this is content</p>
    </div>
</div>


E2:
//child component comps1 var comps1 = { template:`
<div class="child">
    <solt>备用内容</solt>
</div>` } //super Component
<div class="super">
    <comps1></comps1>
</div>

// do render
<div class="super">
    <div class="child">
         备用内容
    </div>
</div>

//Muti solt
嵌入到子组件标签的内容，可以通过给与属性slot不同的值
插槽里的内容会完全向下匹配
比如父组件有N个solt
<app-layout>
    <h1>title</h1>
    <p>content</p>
</app-layout>
得出父组件待分发的内容=>
var item0 = '<h1>title</h1>';
var item1 = '<p>content</p>';
package = [item0,item1];
子组件如下：
solt[n] => solt[0] = package[0]..
solt[n] = package[n];

<div class="container">
    <header>
        <solt></solt>
    </header>
    <body>
        <solt></solt>
    </body>
</div> -->

<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div class="" id="app">
    <sticky>
        <div slot="title">
            <h3>Title</h3>
        </div>
        <div slot="body">
            <p>
                Body foo bar baz ddd
            </p>
        </div>
    </sticky>
</div>
<script>
    Vue.component('sticky', {
        template: `
  <div>
    <div class="wrapper">
      <div>
        <div class="title">
            <slot name="title"></slot>
        </div>
        <div class="body">
            <slot name="body"></slot>
        </div>
      </div>
    </div>
  </div>`
    });

    new Vue({
        el: "#app"
    });
</script>
<style>
    .wrapper {
        display: block;
        width: 180px;
        height: 150px;
        background: yellow;
        border-radius: 10px;
    }

    .title {
        border-bottom: 1px solid red
    }

    .body {
        border-bottom: 1px solid blue
    }
</style>