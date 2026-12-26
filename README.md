# BookStore — Online Bookstore

[中文说明](README.zh-CN.md)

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

## Author

Waylon Wang
