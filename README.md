# BookStore — Online Bookstore

[English](#english) | [中文](#中文)

<a id="english"></a>

## English

A full-stack online bookstore: browse and search books, manage a shopping cart, place orders, and read store announcements, with user accounts and login.

### Features

- Book catalogue browsing and keyword search
- Shopping cart (add, remove, quantity) and order placement
- User registration and login
- Store announcements / notices
- REST API backend with layered architecture (controller → service → mapper)

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vue 2, Vue Router, Vuex, Axios, Element UI |
| Backend | Spring Boot 2.7, MyBatis-Plus |
| Database | MySQL (schema in `database-bookstore/book_store.sql`) |

### Project Structure

```
BookStore/
├── client-bookstore/     # Vue frontend
├── server-bookstore/     # Spring Boot backend
└── database-bookstore/   # MySQL schema
```

### Run Locally

1. Import `database-bookstore/book_store.sql` into MySQL and set the datasource in the backend `application.yml`.
2. Start the backend: `cd server-bookstore && ./mvnw spring-boot:run`
3. Start the frontend: `cd client-bookstore && npm install && npm run serve`

---

<a id="中文"></a>

## 中文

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

## Author / 作者

Waylon Wang
