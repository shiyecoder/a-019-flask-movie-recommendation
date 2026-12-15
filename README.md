# 基于Flask+Vue的电影推荐系统的设计与实现

**项目编号** `A-019`  
**技术栈** Flask / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-019，基于Flask+Vue的电影推荐系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于协同过滤算法的电影推荐系统，通过分析用户观影历史和评分行为，实现个性化电影推荐。采用B/S架构，前后端分离设计。

角色模块对内对外共提供 6 个接口，覆盖列表查询、新增、修改、删除、业务处理等动作，数据主要落在 role、role_menu。

类型模块对内对外共提供 5 个接口，覆盖列表查询、业务处理、新增、修改、删除等动作，数据主要落在 movie_type。

#### 核心功能

**用户认证模块**

- **用户注册**　用户名、密码、昵称、邮箱等。
- **用户登录**　用户名/密码登录，JWT Token认证。
- **登录/注册页面**　样式优化，专业美观。

**权限管理模块**

- **菜单管理**　菜单的增删改查，树形结构，支持多级菜单。
- **角色分配菜单**　为角色分配可访问的菜单。
- **动态菜单**　根据用户角色权限动态获取并渲染菜单。
- **隐藏规则**　在菜单管理和分配菜单中隐藏“菜单管理”选项本身。

**电影管理模块**

- **电影列表**　分页展示，支持搜索（电影名、类型、年代等）。
- **电影详情**　封面、名称、类型、年代、简介、时长等。
- **电影添加/编辑**　使用图片上传组件上传封面，不使用URL。
- **电影删除**　支持单个/批量删除。

- **类型增删改查**　类型名称、描述等。

**评分与推荐模块**

- **用户评分**　用户对电影进行1-5星评分。
- **个性化推荐**　基于协同过滤（用户CF + SVD）的推荐。
- **热门推荐**　冷启动场景下的热门电影推荐。
- **混合推荐策略**　结合热门与内容过滤应对冷启动。

**个人中心模块**

- **个人信息**　查看和修改昵称、邮箱等。
- **头像上传**　上传头像，上传后同步显示在右上角。

- **一屏展示**　首页所有图表在一屏内显示。

**系统管理**

- **用户管理**　用户列表、分页、搜索、禁用/启用。
- **操作日志（可选）**　记录关键操作。

**系统特点**

- **RBAC 权限控制**　基于角色的访问控制，管理员与普通用户拥有独立的页面布局和功能权限，菜单权限动态配置。
- **数据自动导入**　系统启动时自动检测电影表，若为空则从 CSV 文件批量导入初始电影数据，降低部署和演示门槛。
- **双布局设计**　管理员端采用侧边栏布局（MainLayout），普通用户端采用顶部导航布局（UserLayout），用户体验各有侧重。
- **状态驱动**　1 个字段使用枚举值表达业务状态（如 user.status），状态流转在服务层集中处理，前端只做展示。

用户可以对电影进行1.05.0的评分。系统通过唯一索引(user_id, movie_id)保证同一用户对同一电影只有一条评分记录，重复提交时自动更新已有评分。

系统提供多种评分查询接口，包括查询单部电影的用户评分、批量查询多部电影的评分以及获取用户的评分历史记录。

后端基于Flask-SQLAlchemy的paginate方法实现分页，支持按页码和每页条数进行数据分页查询，同时支持多条件动态筛选。

#### 系统设计

- **推荐算法**　Surprise库（基于用户协同过滤 + SVD矩阵分解）。

**推荐算法说明**

- **SVD矩阵分解**　缓解数据稀疏性。
- **基于用户的协同过滤**　找相似用户，推荐其喜欢的电影。
- **冷启动**　新用户/新电影使用热门推荐或内容过滤。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/01.jpg)
[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/02.jpg)

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/03.jpg)
[![演示视频 00:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/04.jpg)

[![演示视频 01:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/05.jpg)
[![演示视频 02:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/06.jpg)

[![演示视频 02:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/07.jpg)
[![电影管理列表页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/08.jpg)

[![个性化推荐页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/09.jpg)
[![电影浏览与评分页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/48d7a74213bd28c9f7a3e846bb9b09aaceddf867/assets/project-details/a-019/10.jpg)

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
