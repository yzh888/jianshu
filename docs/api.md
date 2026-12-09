# API

## GET /api/users

Returns every row of `t_user` as a JSON array.

| Status | Meaning |
|---|---|
| 200 | JSON array of users |
| 500 | Database error (check `db.setting`) |

Example:

    curl http://localhost:8080/jianshu/api/users
    
