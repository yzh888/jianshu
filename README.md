# Jianshu Users API — Servlet + Hutool DB

A small Java Web exercise: a servlet that reads users from MySQL with **Hutool DB** and returns them as JSON, using a DAO + factory layout.

## What it does

- `GET /api/users` returns every row of `t_user` (newest first), wrapped in a `{code, msg, data}` response object and serialised with Gson
- `index.jsp` links to the endpoint so you can try it from the browser
- `UserDaoTest` checks the DAO against the database

## Tech Stack

| Layer | Technologies |
|---|---|
| Web | Java Servlet (`@WebServlet`), JSP |
| Data | MySQL, Hutool DB (`Db.use().query(...)`) configured in `db.setting` |
| Other | Gson, Lombok, JUnit |

## Project Structure

```
src/main/java/com/soft1813/jianshu/
├── controller/   UserController (/api/users)
├── dao/          UserDao + impl/UserDaoImpl (Hutool DB)
├── factory/      DaoFactory
├── entity/       User
└── utils/        ResponseObject (code, msg, data)
src/main/resources/db.setting   database connection and SQL logging options
```

## Running Locally

1. Create a MySQL database `db_jianshu` with a `t_user` table, and set the URL, user and password in `src/main/resources/db.setting`.
2. Build the WAR and deploy it to Tomcat:

```bash
mvn package
```

3. Open `http://localhost:8080/<context>/api/users`.

4. Run `mvn test` to run `UserDaoTest`. It uses the database configured in step 1, so MySQL must be running.
