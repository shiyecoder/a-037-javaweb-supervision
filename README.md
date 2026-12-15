# 基于JavaWeb的教育督导管理系统的设计与实现

**项目编号** `A-037`  
**技术栈** Java

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-037，基于JavaWeb的教育督导管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统采用 SSM（Spring + Spring MVC + MyBatis）+ JSP + MySQL 架构，B/S 模式，面向 教师、学生、督导、管理员 四类用户，提供预约旁听、教学评估（评估/评教/评议）、教研室管理、课程管理、学生学籍、网站公告与轮播图、菜单/角色权限、统计图表等功能。

**用户端样式**　门户网站风格。管理后台：商务专业风格（主色#1E3A8A 深蓝 + #14B8A6 青绿 / #475569 灰，禁用紫色与橙色）。

#### 核心功能

**教师用户**

课程资讯浏览（按编号、名称、类别搜索。点赞、收藏、评论）。教研室信息浏览（按名称、设备、研究方向搜索。点赞、收藏）。课程信息（增删改查。按课程编号、名称、类别搜索）。预约旁听（查询、查看详情、跟踪审核状态）。评估信息（查询、查看。按课程名称、类别、评估选项搜索）。评议信息（查询、查看。按学号、教研室名称、设备、方向、评估选项搜索）。

**学生用户**

- **首页**　轮播图、学校资讯、课程信息推荐。
- 课程资讯（点赞、收藏、评论、提交评估）。
- 学生信息（查/编/删自己。按姓名、专业搜索其他）。
- 班级信息（查询、查看详情。按班级名称、专业、人数搜索）。

**督导用户**

学生信息管理（列表、详情、按姓名/专业搜索）。班级信息管理（按班级名称、专业、人数搜索）。课程信息管理（按编号、名称、类别搜索）。预约旁听管理（提交预约、列表、按课程编号/名称/类别/审核状态搜索、删除/重置）。评教信息管理（查询、筛选、维护、批量删除/恢复）。教研室信息管理（按名称、设备、方向搜索）。评议信息管理（提交评议、列表、按用户姓名/教研室名称/设备/方向/评估选项搜索）。

**管理员**

- **后台首页**　5-7 个统计图表，单屏展示。
- **系统用户管理**　教师、学生、督导、管理员。
- 学生信息管理（增删改查、按姓名/专业搜索、导出）。
- 班级类别管理 / 班级信息管理。
- 课程类别管理 / 课程信息管理。
- 教研室信息管理（含查看评价）。
- **资源管理**　学校资讯（含查看评论、增删改查）。
- 出院记录管理 → 实际为 登录日志/系统日志记录管理。

**用户提出的特殊要求**

- 所有图片字段使用 图片上传组件（不接受 URL 输入）。
- SQL 测试数据丰富，create_time 跨多日真实分布。
- 全局时间格式化函数（前端 formatDate(x, fmt)，后端 DateUtils.format()，Jackson 全局序列化）。
- **隐藏**　菜单管理菜单项 + 分配菜单页面中的"菜单管理"选项。
- 搜索条件下拉框宽度合理（约 160-200px）。
- **个人信息**　可改资料/密码/头像，头像更新后右上角同步。
- 截图中所有功能（系统日志、菜单/角色等）都要实现。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![预约听课管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/01.jpg)
[![预约听课申请界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/02.jpg)

[![评教信息界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/03.jpg)
[![评估信息列表界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/04.jpg)

[![轮播图管理后台界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/05.jpg)
[![轮播图管理前台界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/06.jpg)

[![学生信息管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/07.jpg)
[![评教信息列表界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/08.jpg)

[![评估信息界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/09.jpg)
[![登录界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-037/10.jpg)

图片来自项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-037」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
