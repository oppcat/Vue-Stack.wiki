<!-- 按照组件分解的愿景，一个大型的HTML会按照语意划分为很多个组件，那么组件之间必然存在着写作关系。
vue js 提供的方式有属性传递，事件传递 ， 内容分发

属性 -->

<!-- 如果传递的是一个javascript表达式 -->
<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <child :message=" ms+ ',world'" :age='ages'></child>
</div>
<script>
    var child = {
        props: {
            'message':{
                type: String
            },
            'age':{
                type:Number,
                validator: function (value) {
                    return value > 0 &&value < 60;
                },
                required: true, //missing 
                default: 50
            }
            },
        template: `<div>the params is {{message}}{{age}}</div>`
    }
    new Vue({
        el : '#app',
        components:{ child},
        data: function () {
            return {
                ms : 'hi',
                ages: 40
            }
        }
    });
</script>


Vue.component('example', {
   props: {
       propA: Number,
       propB: [String,Number],
       propC: {
           type: String,
           required: true
       },
       propD: {
           type: Number,
           default: 100
       },
       proE: {
           type: Object,
           default: function(){
               return {message: 'hello'}
           }
       },
       propF: {
           validator: function(){
               return value > 40;
           }
       }
   }
})