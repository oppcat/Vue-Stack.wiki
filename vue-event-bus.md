<!-- Event-Bus -->
<!-- q 编写一个组件：
1.点击一个按钮，另一个按钮数字加1 -->
<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <bar></bar>
    <foo></foo>
</div>
<script>
    var bus = new Vue();
    var bar = {
        data : function(){
            return{
                tick: 0
            }
        },
        template:`<button v-on:click="inbar">{{tick}}</button>`,
        methods: {
             inbar : function(){
                 //Event name
                 bus.$emit('increasefoo');
             },
             increasebar: function(){
                 this.tick++;
            }
        },
        mounted : function(){
            //register
            bus.$on('increasebar',this.increasebar);
        }
    }
    var foo = {
        data : function(){
            return{
                tick: 0
            }
        },
        template:`<button v-on:click="infoo">{{tick}}</button>`,
        methods: {
             infoo : function(){
                 bus.$emit('increasebar');
             },
             increasefoo: function(){
                 this.tick++;
             }
        },
        mounted : function(){
            //register
            bus.$on('increasefoo',this.increasefoo);
        }
    }
    new Vue({
        el: "#app",
        components :{foo,bar}
    })
</script>

//可以总结得出 Event-bus 通过 $on register key :EvnetName  value: EventInstance
=> vueInstance.$on =>eventArray = {
     EvnetName1: EventInstance1,
     EvnetName2: EventInstance2
}

=> EventFire => vueInstance.$emit =>
eventArray.keys()=> EvnetName1
=> will invoke  the event instance

