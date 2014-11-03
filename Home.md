##### The Rails Way


##### Ruby Gems

- 已添加 font-awesome 为例子
- 说一下 bundler
- 提一下 rubygems.org
- 主要是服务动手开发流程，如果方便的话就多少说几句背景知识
- 或者如果有合适的章节，直接把添加 font-awesome 的步骤插进去也行

##### 数据的仓库

创建

    rails g model issues title:string content:string

先用 sql 语句敲几个命令，然后马上转到用 activerecord 语句来插入 Issue 的数据，重构一下页面。

- 先创建数据库
- 安装 squeal pro
- 用 sql 命令敲一些日常任务
- 快速切换到 rails c
- 可以分成多个视频


##### 给网页加上耳朵

开始表单讲解。如果用户能自己从网页提交新 issue 数据，那是用起来才算方便。这就要用到 form 表单了，表单相当于网页的耳朵，用来听取用户发出的声音。

- form_for 的 learning curve 非常的 steep 
  - params[:things]
  - complex routes requirements
  - model should be there
  - Blog.new(params[:blog])
  - post action
  - strong params

最好能把这个坡拉缓，提前用用 post/model/params/rails console 等工具。

### 思路
- http://guides.rubyonrails.org/getting_started.html 都是好思路


中级内容先不讲：

session 管理，current_user 是怎么来的, authentication ...
复杂的 route 中级中最好也别讲
打造常用 form 使用技巧集合

- 一动手做成一个东西为主线，看看能不能把 railsforzombies 中最过瘾的东西也弄过来

一边动手，一边引出 generator migration partial helper layout 这些概念
一些很重要的概念如 get/post 什么是 REST 都不能讲
form_tag 等这些重要的功能也不能往深处讲，不然就拔不出来了
内容就非常丰满了
如果篇幅允许，讲一下部署到 digitalocean

例子还是选择 http://offline.happycasts.net/

评论和 News 中多给加上一个 author_name
