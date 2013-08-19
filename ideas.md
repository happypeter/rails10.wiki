10 chapters, each for one week
5 videos in each chapter

Sinatra does not have routing, and view+controller+stuff can be put in one file, you don't have to define a class before you do anything, so let's talk about before we dive into Rails.

服务人群：
一个好的教程的诞生需要作者始终想着他在对谁讲这些内容。
- 这些同学没有 web 开发基础
- 他们学这个是为了，施展自己的创造里，做出精湛的 web app, 而不是去考试。

所以教程要从 0 开始做，步步为营。要让大家做出东西，同时要让大家理解。没有冗长的理论，只有保证不让大家迷路的实用性知识。

rails10 中要避免求全，例如完全介绍 windows 下的安装。编辑器不要做强行要求，只是推荐 vim. 不要聊太多 vim 的知识，不用 vim 的人会很反感。Edit: 如果你是个 pragmatic 的程序员，如果你认为 opinionated 是对的，那么为了避谈发杂的编辑器，而推荐大家用 gedit 是不厚道的行为。所以和 ruby 和 git/bash 等东西一样，还是要恰当的聊。

顺序还是象我年前 happycasts 线下活动的思路一样，先前端，通过写html让大家熟悉系统和编辑器的使用，JS不和RAILS混在一起出来。HTML的F0RM讲完后顺势引入Server的概念，cGI，RACK，Sinatra，总之就是要概念拆分。

rails10 中每推荐一本书，最好给出类似书的书评。考证要周密，最好推荐要鲜明确凿，只推荐一本。

ruby 语言本身的学习，不用太细。类似于学 git, 够我们这套课程用就好。当人们会写诗了再去咬文嚼字也不迟。

jquery 可以讲，突出动手，动手的快乐成为课程的买点。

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

  "show don't tell" is great, but this has gone too far. Too many new concepts flow out the same time. I will go "show don't tell" myself, but I will control the number of new concepts in each go. And I make make good examples so that things come natural to people.

- [TDD](http://www.youtube.com/watch?NR=1&v=bOdn9EdUquo&feature=endscreen) is nice.

- [SublimeText2](http://www.youtube.com/watch?NR=1&v=bOdn9EdUquo&feature=endscreen) really really sexy and newbie friendly, and a bit better to use for teaching as well Edit: but it's $70 for the license, and I can use nerdtree for vim, if I want to show people the file tree structure anyway.


### sinatra or not?
http://ruby-china.org/topics/10425

@yedingding
Sinatra 原语太多，做 API 还可以，但是做 API 应该不是初学者的诉求。做 Site 就要面临各种选择要用什么，这些可能就是初学者的门槛。我觉得尽量不让用户做选择，另外，不要过早的看到 Rack 这四个字。

### ref

http://www.ucai.cn/course/chapter/2/7/7
这套课的角度和我想要在 Rails10 做的很类似，介绍 http，sql，等基本概念在先。