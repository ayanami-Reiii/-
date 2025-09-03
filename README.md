# -
旅游攻略帖子平台是一个基于前后端分离架构的Web应用，采用Spring Boot + Vue.js技术栈开发。前端使用Vue.js构建单页面应用，通过Axios与后端API交互，并集成Element UI组件库和WangEditor富文本编辑器。后端基于Spring Boot构建RESTful API，采用JWT进行身份认证，使用MyBatis作为ORM框架与MySQL数据库交互。  项目实现了用户管理、帖子发布审核、评论互动等核心功能。通过JWT令牌实现无状态认证，Axios拦截器自动携带Token。采用parent_id自关联设计实现多级评论，帖子状态机管理内容审核流程。Nginx部署前端静态资源并配置反向代理转发API请求到后端服务。  
