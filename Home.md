### 课程大纲

##### 简介
##### 用 vagrant 安装虚拟机
##### 安装 rails
##### 创建 rails 项目
- 如果上一集内容太少，那就和并

##### 先写一个静态的首页
- public/ 里面创建一个 index.html
- 先写一个简单的 header 和 footer ，给出一个 layout.css 控制样式，css 不讲，在文字稿里面贴出来
- hero 部分就都写上吧，其实也就一个背景图，welcome.css
- 不写 issue list 了，回头再加
- 另加一个 about 页面吧，拷贝 welcome 页面，里面给最简单的内容

##### 重构，重构，重构
- 标题要有冲击力，有趣，不要太直白
- 有必要的话就加上这一集，不然就算逑
- 没有那么固定，最终还要照顾视频的长度，和观感
- 所以临时调节一些章节安排没关系


##### The Rails Way

从 route 作为入口，到 controller 再到 view 中，把静态网页的内容给放到 view 里面，
这样就可以用 erb 了，才会有 layout 和 partial 的概念出来。

对于前端代码本身，rails 也内置了很好的支持。
- 不用 layout 就没有 jquery 的自动加载
- 引入 sass 的概念。
- 慢慢弄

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

### 思路
- 由一个静态页面抽出 partial 和 layout 这些概念，以及讨论 css 的各种功能是很好的一个引出概念的流程。
- 同样的一个好流程是：从 route -> error -> 建立 controller#action -> error -> 建立 view
- http://guides.rubyonrails.org/getting_started.html 都是好思路
- 挺好，不管怎么说 database 和 model 都要放到之后讲
- 再之后就是讲 migration 了
- 除非笨办法特别能够解释清楚概念，不然还是要用日常开发中最真实的流程来做的，举个例子，可以手动先敲出来一个 controller 但是
  也要告诉大家 rails g controller 是非常常用的。


- 课程素材的选取以做成东西为导向，不用因为一个概念很重要就非要讲，项目用不到的就不讲了。
- 讲课的思路也就以正常的动手思路为导向。不必兼顾太多。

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

### Ref

- LRTHW 我最喜欢，符合我自己比较喜欢的教学方式：

  - learn by doing
  - show don't tell
  - foolproof

- [rails tutorial video](http://www.youtube.com/watch?v=MiAz0DnnY_k&feature=youtu.be)


