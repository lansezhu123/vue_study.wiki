今天早上学习vue-router的时候敲了两个小时，找了一个小时问题，终于知道问题之坑在哪里，希望我的问题可以帮助初学vue的童鞋，下面直接看代码吧，简单粗暴。总结记录，以免以后犯下同样的错误
onst router = new VueRouter({
  mode: 'history',
  base: __dirname,
  routes:[//   ***重点在这里是routes而不是routers，否则<router-view>标签是真的不会显示的***
    {path:'/',name:'Home',components:{
      default:Home,
      left:first,
      right:second
    }},
    {path:'/second',name:'Home_Second',component:second},
  ]
})
--------------------- 
作者：超级无敌美少女二宝 
来源：CSDN 
原文：https://blog.csdn.net/u011215281/article/details/78642801 
版权声明：本文为博主原创文章，转载请附上博文链接！