# ES6变化
### let与const
	let：无变量提升，不能重复定义，有定义域
	const：指向不变

### 解构赋值
	let [a,b,c,d,e]='hello'
	let [a,b,c]=[1,2,3]

### Symbol
	非对象，是一种原始数据类型

### 字符串。方法
	1、重复
		str.repeat(2)
	2、补齐
		str.padStart(5,'a')//aastr
		str.padEnd(5,'b')//strbb
	3、模板字符串
	”`${}`"

### 数值
	1、最大最小安全数

### 对象
	1、对象拓展运算符

### 数组
	1、Array.from( )实现数组深拷贝
	2、arr.find()、arr.findIndex()
	3、arr.flat() 实现嵌套数组转一维数组、去掉空位
	4、数组拓展运算符

### 箭头函数、Promise、async、genertor函数
	
***

# Promise&async
### 定义：
1、是一个构造函数
2、用来封装一个异步操作可以获取成功/失败的结果值

## 异步操作：
1、fs文件操作
	require('fs').readFile('./index.html',(error)=>{})
2、数据库操作
3、AJAX
	$.get('./server',(data)=>{})
4、定时器
	setTimeout(()=>{},2000)

### 目的：
	支持链式调用、解决回调地狱问题

### elip：
console.log(1)
const p=new Promise((resolve,reject)=>{
	setTimeout(()=>{
		let n=Math.random(1,100)
		if(n<=30){
			resolve(n)
		}else{
			reject(n)
		}
	},1000)
})
p.then((value)=>{
	console.log(2)
	alert(`promise成功,值为${value}`)
},(reason)=>{
	console.log(2)
	alert(`promise失败,值为reason${reason}`)
})


setTimeout(()=>{
		let n=Math.random(1,100)
		if(n<=30){
		alert(`promise成功,值为${n}`)
		}else{
		alert(`promise成功,值为${n}`)
		}
	},1000)
console.log(2)
### API
Promise.resolve() //返回成功或失败的promise
Promise.reject() //返回失败的promise
Promise.all([]) // 数组内n个promise对象，只要有一个失败则失败，成功则返回一个成功的数组
Promise.race([]) //数组内n个promise，成功返回一个成功的数组，由第一个改变状态的promise对象决定


### async 函数
return为一个promise对象，状态为return的对象决定

### await表达式
一般await一个primise对象，返回的是promise成功的值


***

# ajax

### xhr：

const xhr=new XMLHttpRequest()
xhr.open('GET','http://wuyou.com/com/get?name=tony&age=23')//get
xhr.send()
xhr.onreadyStatechange=function(){
	if(xhr.readyState === XMLHttpRequest.DONE && xhr.status === 200){
		console.log(JSON.parse(xhr.responseText))
	}
}
xhr.open('POST','http://wuyou.com/com/get?name=tony&age=23')//post
xhr.setRequestHeader('Content-Type','application/x-www-form-urlencoded')
xhr.send(params)
xhr.onreadyStatechange=function(){
	if(xhr.readyState === XMLHttpRequest.DONE && xhr.status === 200){
		console.log(JSON.parse(xhr.responseText))
	}
}


### axios:

(async ()=>{
	const baseUrl=axios.create({
		baseURL:'http://wuyou.com'
	})
	const res1=await axios.get(‘c',{
		params:params
	})
	const res2=await axios.get(‘http://wuyou.com/com/post',params)
	baseUrl.interceptors.request.use(config=>{//此处可做身份认证
		console.log('发送了请求')
		return config
	})
	baseUrl.interceptors.response.use(config=>{
		console.log('发送了请求')
		return config
	})
	})()


### fetch:

fetch('http://wuyou.com/com/post',{
method: 'POST',
body:JSON.stringfy(params)
headers:{
	'Content-Type':'application/json'
}
}).then((res)=>{
	if(res.ok){
		return res.json()
	}
}).then(data=>{
	console.log(data)
})


