本 repo 的这门课时绝对的 from scratch 课程，所以作为 teaser 是应该做成一个小 demo 的。
相应的思路拓宽的知识点，虽然也都是实用的，不要讲。
甚至有些地方也可以让观众存疑，一些结构描述性的内容虽然很重要，也可以先放放。

http://happycasts.net/episodes/50?autoplay=true

知识点到为止，像 bundle 就说的太细了，就说是安装一些 Gemfile 里的依赖包就行了
也不要运行不实用的 scaffolding，慢慢来，可以先手动创建，再运行一些常用的 generator
动手类课程也不是越快把东西做成越好，而是让大家没动一步都有直接的成就感就好

既然是动手类 teasing 的项目：

安装环境要有，赞同 https://laracasts.com/series/laravel-5-from-scratch/episodes/1

由于环境搭建已经花了大篇幅了，所以代码中就只是实现一些基本的 CRUD 操作就得了，加上 auth 就太复杂了

railsforzombies 中也没有 auth
https://laracasts.com/series/laravel-5-from-scratch 也没有
DHH 15min 的那个视频中得例子，再稍微丰满一下就好了

一边动手，一边引出 generator migration partial helper layout 这些概念
一些很重要的概念如 get/post 什么是 REST 都不能讲
form_tag 等这些重要的功能也不能往深处讲，不然就拔不出来了
内容就非常丰满了
如果篇幅允许，讲一下部署到 digitalocean

例子还是选择 http://offline.happycasts.net/

把用户管理部分去掉就行了
评论和 News 中多给加上一个 author_name
