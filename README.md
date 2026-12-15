# 基于SpringBoot+Vue的心晴校园

**项目编号** `A-128`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-128，基于SpringBoot+Vue的心晴校园」。具体材料以回复为准。

## 项目简介

"心晴校园"是一套融合AI辅助模块的校园心理健康管理系统。系统采用SpringBoot+MyBatis构建后端，Vue3+ElementPlus构建前端，MySQL存储数据，集成AI情感分析与智能咨询功能，实现心理档案管理、标准化量表测评、AI智能咨询、预约管理、数据可视化、健康资讯推送等核心功能。

#### 适用角色

- **学生**　系统主要用户，可进行心理测评、AI咨询、预约咨询师、查看健康资讯等。
- **心理咨询师**　管理量表、查看学生测评与情绪分析、管理预约、发布健康资讯。
- **管理员**　管理用户、咨询师、健康资讯分类、系统配置、角色与菜单权限。

#### 核心功能

**公共功能**

- **登录/注册**　用户注册（学生角色）、登录、退出登录。
- **个人信息管理**　修改个人信息、修改密码、上传头像（头像同步显示在右上角）。
- **动态菜单**　根据角色权限动态加载菜单。

**学生功能**

- **心理测评**　查看量表列表、选择量表进行测评、填写问卷、提交并查看测评结果、查看历史测评记录。
- **AI心理咨询**　输入文本进行情绪分析、获取情绪识别结果及强度评估、AI对话咨询、查看历史对话记录。
- **咨询预约**　查看咨询师列表及排班、提交预约申请、查看预约状态、取消预约。
- **个人心理档案**　查看测评记录、情绪分析记录、咨询记录。
- **健康资讯**　浏览心理健康文章、查看文章详情。

**心理咨询师功能**

- **心理测评管理**　发布/编辑心理量表及题目、查看学生测评结果与历史记录。
- **AI辅助分析**　查看学生情绪分析结果、情绪变化趋势、辅助判断心理状态。
- **咨询预约管理**　查看预约列表、审核/确认/拒绝预约。
- **健康资讯管理**　发布/编辑/删除心理健康文章。

**管理员功能**

- **用户管理**　用户列表（分页+搜索）、添加/修改/删除用户、分配角色。
- **咨询师管理**　添加/审核/管理咨询师信息。
- **菜单管理**　菜单的增删改查（隐藏菜单管理选项本身）。
- **角色管理**　角色的增删改查、为角色分配菜单权限。

- **状态驱动**　7 个字段使用枚举值表达业务状态（如 menu.visible、user.gender、user.status），状态流转在服务层集中处理，前端只做展示。

- **展示列**　学生ID / 咨询师ID / 预约时间 / 状态(待审核/已确认/已拒绝/已完成/已取消) / 备注 / 干预方案记录 / 创建时间。
- **展示列**　咨询师ID / 排班日期 / 开始时间(如09:00) / 结束时间(如11:00) / 状态(1-可预约 0-已满) / 创建时间。
- **展示列**　标题 / 内容 / 发布人ID / 分类ID / 封面图片路径 / 浏览量 / 状态(1-已发布 0-草稿) / 发布时间。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 role、menu、role_menu）建立索引，16 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![心晴校园登录](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/01.jpg)
[![心晴校园注册](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/02.jpg)

[![管理端工作台](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/03.jpg)
[![角色与用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/04.jpg)

[![咨询师管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/05.jpg)
[![量表管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/06.jpg)

[![测评记录管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/07.jpg)
[![咨询预约管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/08.jpg)

[![咨询排班](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/09.jpg)
[![资讯管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/0dbcb41bb17bc542fb0e97e9f6f925c9360f5565/assets/project-details/a-128/10.jpg)

图片来自本地运行截图（演示数据）。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
