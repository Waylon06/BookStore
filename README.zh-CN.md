# BookStore — Online Bookstore

[English](README.md)

一个全栈网上书店：浏览和搜索图书、管理购物车、下单购买、查看店铺公告，带用户注册与登录。

### 功能

- 图书目录浏览与关键词搜索
- 购物车（添加、删除、改数量）与下单
- 用户注册与登录
- 店铺公告
- REST API 后端，分层架构（controller → service → mapper）

### 技术栈

| 层 | 技术 |
|---|---|
| 前端 | Vue 2、Vue Router、Vuex、Axios、Element UI |
| 后端 | Spring Boot 2.7、MyBatis-Plus |
| 数据库 | MySQL（建表脚本在 `database-bookstore/book_store.sql`） |

### 项目结构

```
BookStore/
├── client-bookstore/     # Vue 前端
├── server-bookstore/     # Spring Boot 后端
└── database-bookstore/   # MySQL 建表脚本
```

### 本地运行

1. 将 `database-bookstore/book_store.sql` 导入 MySQL，并在后端 `application.yml` 中配置数据源。
2. 启动后端：`cd server-bookstore && ./mvnw spring-boot:run`
3. 启动前端：`cd client-bookstore && npm install && npm run serve`

## 作者

Waylon Wang
