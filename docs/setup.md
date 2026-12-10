# Local setup

1. Create the database and the `t_user` table in MySQL.
2. Copy `db.setting` and set the URL, user and password for your database.
3. Build the WAR with `mvn package`.
4. Deploy `target/jianshu.war` to Tomcat 9 and open `http://localhost:8080/jianshu/api/users`.
