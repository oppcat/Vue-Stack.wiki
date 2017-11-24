<script src="https://unpkg.com/vue/dist/vue.js"></script>
<div id="app">
    <counter></counter>
</div>
<script>
    var a = {
        data() {
            return { count: 1 }
        },
        methods: {
            inc() { this.count++ },
            decrease() { this.count-- }
        },
        render: function (h) {
            // var self = this;
            var buttonAttrs = {
                on: { click: this.inc },
                domProps: {
                    innerHTML: '+'
                },
            };
            var spanAttrs = {
                on: { click: this.inc },
                domProps: {
                    innerHTML: this.count.toString()
                },
            };

            var divAttrs = {
                on: { click: this.decrease},
                domProps: {
                    innerHTML: this.count.toString()
                },
            }
            var span = h('span', spanAttrs, []);
            var button = h('button', buttonAttrs, []);
            return h('div'
                , {},
                [
                    span,
                    button
                ])

        }
    }

    new Vue({
        el: '#app',
        components: {
            counter: a
        }    
}
    )

</script>