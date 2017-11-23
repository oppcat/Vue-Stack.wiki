<!-- q 编写一个程序 每隔2秒切换一次界面上的数据【使用 vue components 动态挂接  】
 -->
 <script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <!-- <template v-if="currentIndex == 0">
        <com1></com1>
    </template>
    <template v-if="currentIndex == 1">
        <com2></com2>
    </template>
    <template v-if="currentIndex == 2">
        <com3></com3>
    </template> -->
    <!-- <com1 v-if="currentIndex == 0"></com1>
    <com2 v-if="currentIndex == 1"></com2>
    <com3 v-if="currentIndex == 2"></com3> -->
    <component v-bind:is="currentComps"></component>
</div>
<script>
    var com1 = {
        template: `<div>this is componment1</div>`
    }
    var com2 = {
            template: `<div>this is componment2</div>`
        }
    var com3 = {
            template: `<div>this is componment3</div>`
        }
    new Vue({
        el: '#app',
        data : function () {
            return {
                currentIndex: 0,
                compsArray: ['com1', 'com2', 'com3'],
                currentComps: com1
            };
        },
        components: { com1 ,  com2, com3},
        methods: {
            trigger :function(){
                console.log(this.currentIndex);
                this.currentIndex++;
                this.currentIndex = this.currentIndex%3;
                this.currentComps = this.compsArray[this.currentIndex];
            }
        },
        mounted: function() {
            console.log('hello vue');
            setInterval(this.trigger,2000);
        }
    });
</script>