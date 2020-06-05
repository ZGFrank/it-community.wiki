Welcome to the it-community wiki!
## 项目介绍
本项目为大学生IT社区，是本人大学本科毕业设计，采用前后端分离是开发。后端使用Spring boot框架，使用Elasticsearch实现文章检索，使用FastDFS实现文件的存储，使用Redis实现缓存；前端使用Vue.js+ElementUI构建，富文本编辑器使用[vue-quill-editor](https://github.com/surmon-china/vue-quill-editor),Markdown编辑器使用[mavonEditor](https://github.com/hinesboy/mavonEditor)；文章推荐使用Python编写的一个简单的基于LFM模型的定时离线推荐任务。
## 系统功能
系统包含前台和后台，前台主要有交流模块（文章推荐、文章搜索、系统通知、周热议榜、周评论榜、文章编辑、文章查看、评论、点赞、收藏、举报、删除、置顶等）、案例模块（案例提交、案例查看、我的案例、点赞、删除、编辑等）、需求模块（需求提交、需求查看、删除、编辑等）以及基础模块 （个人中心、我的消息、我的主页、基础设置等）。系统后台包含内容管理（分类管理、文章管理）、案例管理（申请列表、案例列表）、需求管理（申请列表、需求列表）、用户管理、以及系统管理（通知管理、权限管理、角色管理、管理员管理）。
## 系统部署
本系统部署在VirtualBox安装的Linux操作系统上（CentOS7），通过Docker安装MySQL、Reids、ES、FastDFS、Nginx镜像，并生成容器（注意FastDFS也会用到Nginx注意不要端口冲突）。将前端通过Vue脚手架构建，将构建好的项目部署到Nginx中；后端项目通过编写Dockerfile文件生成docker镜像，然后生成Docker容器。对于跨域访问的问题可以通过Nginx反向代理来实现，也可以打后端项目中处理跨域请求的类来实现。
## 项目展示
项目前台界面模仿Layui社区实现。
