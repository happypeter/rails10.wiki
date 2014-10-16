- [[ideas]]
- [[课表]]



中级内容先不讲：

session 管理，current_user 是怎么来的, authentication ...
复杂的 route 中级中最好也别讲
打造常用 form 使用技巧集合

- 一动手做成一个东西为主线，但是过程中穿插一些动画幻灯片相信能够增色：https://github.com/happypeter/rails10/issues/21

* 这个课肯定是最最入门级的课程了
  * 我们需要一个 admin 的人，有权利去关闭所有人的 issue
    我们就可以基于这一点来讲解 csrf 攻击以及 strong parameters 的作用
  * rails 的很多功能点让大家不知所云，我们这门课要给大家掰开一些东西。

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
