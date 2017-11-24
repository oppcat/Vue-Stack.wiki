<!-- 使用事件
每个vue实例都有事件接口，组件是一个具体的Vue实例，因此也有事件接口，用来发射和接受事件，
具体如下
1.绑定事件 $on(event)
2.触发事件 $emit(event)


q 我们假设一个案例来说明事件通讯。此案例中，有一个父组件绑定在#app上，
还有两个按钮组件，点击任何一个按钮让自己的计数器加1，并且让父组件内的一个计数器加1 -->


<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <div>{{total}}</div>
    <comps ref="c1" @inc="inc"></comps>
    <comps ref="c2" @inc="inc"></comps>
</div>
<script>
    var comps = {
        data: function () {
            return {
                count : 0
            }
        },
        methods:{
            inc : function () {
                this.count++;
                this.$emit('inc');
            }
        },
        template: `<button @click="inc" style="background-color:red;"></button>`
    }

    new Vue({
        el : "#app",
        data :function(){
            return {
                total: 0
            }
        },
        components:{ comps},
        methods:{
            inc : function(){
                this.total++;
            }
        },
        mounted: function(){
            // // binding
            // this.$refs.c1.$on('inc',this.inc);
            // this.$refs.c2.$on('inc',this.inc);
            
        }
    });
</script>
