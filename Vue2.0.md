## 生命周期
1、beforeCreate
`Vue实例创建，data不可用、模板未编译`

2、create
`vue实例已创建，data和methods可以获取、模板未编译`

3、beforeMount
`完成模板编译，但是未挂载到页面`

4、mounted
`模板编译好且挂载到页面`

5、beforeUpdate
`data内的数据发生变化，挂载对象发生变化、但是页面挂载的还未更新`

6、updated
`data更新导致的页面挂载数据也更新完成`

7、beforeDestroy
`Vue实例被销毁之前，vue实例还能用`

8、destroyed
`实例指示的所有东西都会解除绑定，事件监听器也都移除，子实例也被销毁、`

9、activated
	`keep-alive内的生命钩子
		定义：keep-alive是vue自带的组件，用于缓存组件，提升性能`

## 组件通信
父---子

	父组件使用v-bind，
	子组件使用props:{}接收

子---父

	子组件使用this.$emit('自定义事件名称',data)，
	父组件在标签内写@自定义事件名称=父组件方法，在父组件methods中定义父组件方法


兄---弟

	创建一个中转bus 
		import Vue from 'vue'
		export default new Vue
	
	传值
		兄
			import bus from '@/common/bus'
			bus.$emit('自定义事件名称',data)，
		弟
			import bus from '@/common/bus'
			在弟组件mounted中、使用bus.on('toFooter',(broData)=>{
				this.msg=broData
			})

## watch、computed、methods

computed（计算属性）

	声明变量直接return出来，加载时赋值计算
		1、如果内部某个值改变了，计算属性会检测到进行返回()
		2、computed有缓存
watch（监听属性）

	监听已有变量，当变量改变时调用该方法
		1、当监听到的数据发生变化时，才会调用方法
		2、可以异步操作
methods（方法）

	声明方法
		1、无缓存

## Vuex（状态管理模式）
### 一、属性
	state
		类似于组件中的data，存放数据
	getters
		类似于compute，计算属性（有缓存）
	mutations
		类似于methods（同步），存放方法
	actions
		提交mutations（异步）
	Modules
		将以上四个属性细分，让仓库更好管理、即分层结构
	在配置页面中	
		`export default new Vuex.Store({
                       modules:{
                          cart,
                          path
                      }
                 })`
          在使用页面中...mapState()
          `import {mapState,mapMutations,mapActions} from 'vuex'`
             export default{
             name:'home',
             computed:{
               ...mapState(['str','arr','num'])
              },
             methods:{
               ...mapMutations(['btn','add'])
               ...mapActions(['changeAdd'])
              }
          }

### 双向数据绑定原理
定义：当数据变化，视图会自动更新，视图变化数据也会更新<br>
原理：数据劫持+发布订阅者模式<br>
实现：采用Object.defineProperty()对数据进行劫持来监听数据变化，并通过getter/setter方法对数据进行读写，其次vue通过发布订阅者模式，维护一个订阅者数组，当数据发生变化时，vue会通知所有订阅者进行更新，因此当用户在页面上进行修改时，Vue会更新对应的数据，并且通知所有订阅者更新视图，同时当数据发生变化时，vue也会更新对应视图

### 双向数据绑定原理


    `class Vue {
        constructor(options) {
            this.options = options;
            this.el = document.querySelector(options.el);
            this.data = options.data;
            this.watchEvent = {};
            this.proxyData();
            this.compile(this.el);
        }
        proxyData() {
            // 用this做代理this.data
            for (let key in this.data) {
                Object.defineProperty(this, key, {
                    get() {
                        return this.data[key];
                    },
                    set(val) {
                        this.data[key] = val;
                        // 视图跟新
                        console.log(this.watchEvent);
                        this.watchEvent[key].forEach((item, i) => {
                            item.update();
                        });
                    }
                });
            }
        }
        compile(node) {
            node.childNodes.forEach((item, index) => {
                if (item.nodeType === 1) {
                    if (item.hasAttribute('@click')) {
                        //绑定事件
                        let vmKey = item.getAttribute('@click');
                        item.addEventListener('click', () => {
                            this.options.methods[vmKey].call(this);
                        });
                    }
                    if (item.hasAttribute('v-model')) {
                        //双向绑定事件
                        let vmKey = item.getAttribute('v-model');
                        item.value = this[vmKey];
                        item.addEventListener('input', () => {
                            this[vmKey] = item.value;
                        });
                    }
                    if (item.childNodes.length > 0) {
                        // 解析模板
                        this.compile(item);
                    }
                }
                if (item.nodeType === 3) {
                    // 解析模板
                    let reg = /\{\{(.*?)\}\}/g;
                    let text = item.textContent;
                    item.textContent = text.replace(reg, (match, vmKey) => {
                        let watcher = new Watch(this, vmKey, item, 'textContent');
                        if (this.watchEvent[vmKey]) {
                            this.watchEvent[vmKey].push(watcher);
                        } else {
                            this.watchEvent[vmKey] = [watcher];
                        }

                        return this.data[vmKey];
                    });
                }
            });
        }
    }

    class Watch {
        constructor(vm, key, node, attr) {
            this.vm = vm;
            this.key = key;
            this.node = node;
            this.attr = attr;
        }
        update() {
            this.node[this.attr] = this.vm[this.key];
        }
    }

    new Vue({
        el: '#app',
        data: {
            str: ['1a', 'ss', 'dd'],
            str1: {
                a: 1
            }
        },
        methods: {
            clickName() {
                this.str.splice(this.str.length, 1, '11234');
                console.log(this.data);
                console.log(this.str);
            }
        }
    });`