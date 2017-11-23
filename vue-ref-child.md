<!-- 编写一个网页应用，父组件引用子组件。实现子组件的求和 -->
<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <count ref="c1"> </count>
    <count ref="c2"></count>
    <button @click="sum">sum</button>
    <input v-model="total"></input>
</div>
<script>
    var count = {
        data: function() {
            return {
                co : 0
            };
        },
        methods:{
            inc : function () {
                this.co++;
            }
        },
        template:`<button @click="inc">{{co}}</button>`
    }
    new Vue({
        el: '#app',
        data: function(){
            return {
                total:0
            };
        },
        components:{ count},
        methods:{
            sum: function(){
                this.total = this.$refs.c1.co + this.$refs.c2.co;
            }
        },

    });
</script>
父组件通过$refs引用