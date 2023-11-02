### 发布订阅者模式
`            let e = {
            // 存订阅者
            callback: [],

            on(call) {
                this.callback.push(call);
            }, // 发布者

            emit(value) {
                this.callback.forEach((item) => {
                    item(value);
                });
            }
        }; // 订阅

        e.on(function (value) {
            console.log('张三订阅' + value);
        });

        e.on(function (value) {
            console.log('李四订阅' + value);
        });

        e.on(function (value) {
            console.log('王五订阅' + value);
        }); // 发布

        e.emit('中央日报');`