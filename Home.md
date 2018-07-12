Welcome to the vhr wiki!
1.权限数据库设计
江南一点雨 edited this page on 6 Jan · 10 revisions
 Pages 34

Find a Page…
Home
1.权限数据库设计
10.角色资源关系管理
11.用户角色关系管理
12.部门数据库设计与存储过程编写
13.递归查询与存储过程调用
14.Tree树形控件使用要点
15.职位管理和职称管理功能介绍
16.组件复用
17.[题外话]利用git标签回退至任意版本
18.员工基本信息管理功能介绍
19.SpringBoot中自定义参数绑定
2.服务端环境搭建
20.高级搜索功能介绍
21.Excel导入导出效果图
Show 19 more pages…
Clone this wiki locally

https://github.com/lenve/vhr.wiki.git
权限数据库主要包含了五张表，分别是资源表、角色表、用户表、资源角色表、用户角色表，数据库关系模型如下：

p274

关于这个表，我说如下几点：

1.hr表是用户表，存放了用户的基本信息。

2.role是角色表，name字段表示角色的英文名称，按照SpringSecurity的规范，将以ROLE_开始，nameZh字段表示角色的中文名称。

3.menu表是一个资源表，该表涉及到的字段有点多，由于我的前端采用了Vue来做，因此当用户登录成功之后，系统将根据用户的角色动态加载需要的模块，所有模块的信息将保存在menu表中，menu表中的path、component、iconCls、keepAlive、requireAuth等字段都是Vue-Router中需要的字段，也就是说menu中的数据到时候会以json的形式返回给前端，再由vue动态更新router，menu中还有一个字段url，表示一个url pattern，即路径匹配规则，假设有一个路径匹配规则为/admin/**,那么当用户在客户端发起一个/admin/user的请求，将被/admin/**拦截到，系统再去查看这个规则对应的角色是哪些，然后再去查看该用户是否具备相应的角色，进而判断该请求是否合法。

下图分别是用户表、角色表以及资源表中的部分数据(数据库脚本可以在文末的项目地址中下载，位置resources/vhr.sql)：

p275
p276
p277