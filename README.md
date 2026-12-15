# 基于Flask+Vue的电影推荐系统的设计与实现

**项目编号** `A-019`  
**技术栈** Flask / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-019，基于Flask+Vue的电影推荐系统的设计与实现」。具体材料以回复为准。

## 项目简介

这套电影推荐系统把影片目录、用户评分和个性化推荐放在同一个 Web 应用里。普通用户可以按电影名称、类型或年代寻找影片，在详情页了解封面、简介和时长，用一到五星记录自己的观影偏好。后台负责维护影片与分类，首页看板汇总用户、影片和评分信息，便于查看片库和用户反馈。

#### 用户端与管理端

普通用户登录后可以浏览电影、提交评分、查看个人评分历史，并在个人中心维护昵称、邮箱和头像。电影详情承接从浏览到反馈的操作，个人推荐再把评分结果变成下一次发现影片的入口。用户端使用顶部导航，电影浏览、推荐和个人中心各有对应位置。

管理员使用独立的后台布局。影片可以按关键词查询和分页浏览，维护时可补充名称、类型、年代、时长、简介和封面。分类管理为影片设置统一的类型，便于用户筛选和后台汇总。后台还支持用户查询和启停管理，用户角色与菜单的关联决定各自可以访问的页面。

#### 评分如何进入推荐

系统把用户、电影和评分关联起来，同一用户再次为同一部电影评分时更新已有记录。历史评分可以用来寻找兴趣接近的用户，也可以用来判断个人对不同影片类型的偏好。项目文档给出的方案包含用户协同过滤和 SVD 矩阵分解，用于处理评分分布稀疏的情况。候选影片还可结合用户偏好类型调整顺序，让推荐反映用户自己的评分习惯。

缺少个人评分时，推荐区可以从热门影片或影片分类切入。随着用户留下更多评价，系统可以生成更贴近个人偏好的候选。演示时可对比新账号与已有评分的账号，也可以先为某类电影评分，再观察个人推荐区的变化。推荐结果受当前账户的评分和演示数据影响。

#### 后台看板与技术设计

看板把用户规模、影片数量、评分分布、类型分布和热门影片放在一个页面上。管理员可以先观察片库中哪些类型较集中、哪些影片收到的评价较多，再进入电影或分类管理页面维护对应内容。影片与评分分别记录，系统既能从影片维度汇总评价，也能按用户维度回看评分历史。

项目采用 Flask、Vue 3 和 MySQL。Flask 处理身份认证、影片管理、评分和推荐，Vue 与 Element Plus 提供前端界面，MySQL 保存用户、影片、分类与评分记录。一次完整的演示可以从查看影片详情开始，接着提交或修改评分、打开推荐页，再切至管理端核对影片资料和看板数据。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/01.jpg)
[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/02.jpg)

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/03.jpg)
[![演示视频 00:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/04.jpg)

[![演示视频 01:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/05.jpg)
[![演示视频 02:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/06.jpg)

[![演示视频 02:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/07.jpg)
[![电影管理列表页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/08.jpg)

[![个性化推荐页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/09.jpg)
[![电影浏览与评分页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-019/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 功能要点

- 用户认证模块

- 权限管理模块

- 电影管理模块

- 电影类型管理

- 评分与推荐模块

- 个人中心模块

- 数据统计模块（后台首页）

- 系统管理

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-019」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
