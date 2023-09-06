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


