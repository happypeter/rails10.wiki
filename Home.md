
中级内容先不讲：

session 管理，current_user 是怎么来的, authentication ...
复杂的 route 中级中最好也别讲
打造常用 form 使用技巧集合

- 一动手做成一个东西为主线，看看能不能把 railsforzombies 中最过瘾的东西也弄过来


Rails10
Ref:things that made me excited when I got started
Rails for zombies


Week1; tools
Ignore window, use Mac or Linux use command line, tell people to use command line in the first week, tell people about git and learn a bit with my happycasts or sth. But we will show people how to use all tools along with our coding

Week2: HTML
Tell people about my html7 course, try to encourage people to do more HTML before they start rails. This is the week for the front end. But in this rails10 lesson we will focus on the part of HTML or http that closely related to the backend. It is not about make great pages here, it is forms, request and response etc.

* good ref
http://bashooka.com/inspiration/flat-web-ui-design/
* partial
  在讲解时，不要直接就用 partial，这样大家体会不慎，而应先直接写到页面中去（例如 issue_list)，回头发现要在多个地方复用 partial 然后才显示出 partial 的优势。
本 repo 的这门课时绝对的 from scratch 课程，所以作为 teaser 是应该做成一个小 demo 的。
甚至有些地方也可以让观众存疑，一些结构描述性的内容虽然很重要，也可以先放放。

http://happycasts.net/episodes/50?autoplay=true

知识点到为止，像 bundle 就说的太细了，就说是安装一些 Gemfile 里的依赖包就行了
也不要运行不实用的 scaffolding，慢慢来，可以先手动创建，再运行一些常用的 generator
动手类课程也不是越快把东西做成越好，而是让大家没动一步都有直接的成就感就好

既然是动手类 teasing 的项目：

安装环境要有，赞同 https://laracasts.com/series/laravel-5-from-scratch/episodes/1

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
### Ref

- [http://ruby-china.org/wiki/experience-for-newbes](http://ruby-china.org/wiki/experience-for-newbes)

  这里面提到的记笔记，操作系统选择等问题，rail10 中也应该提到。要避免的是：不要跟新手瞎扯的太远，lisp 大家很可能都没用过，拿出来做对比对新手没有实际帮助。《Ruby程序语言中文版》根本就不适合初学者，为何要聊个没完。系统选 64 位还是 32 位对初学者来说没有必要在意，因为后期转换是没有成本的。还是要在说每句话的时候都要想着读者是否有收获，而不是想着炫耀自己。
- [http://www.ruby-doc.org/docs/ProgrammingRuby/](http://www.ruby-doc.org/docs/ProgrammingRuby/)

   rails10 不要去追求理论美感，这些东西有牛人们在他们的书里已经写的很好了。 rails10 注重的是动手做出美丽的项目。
- LRTHW 我最喜欢，符合我自己比较喜欢的教学方式：

  - learn by doing
  - show don't tell
  - foolproof

- [rails tutorial video](http://www.youtube.com/watch?v=MiAz0DnnY_k&feature=youtu.be)


