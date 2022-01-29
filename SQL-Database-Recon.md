# Tests

If something of what was said below was 
not clear to you, then you can refer to the tests, 
which were the source of information and code: [Click to redirect](https://github.com/ItzStonlex/Recon/tree/main/sql-database-recon/src/test/java/org/itzstonlex/recon/http/)

---

# How to create SQL connection?


The `SQLDatabaseRecon` module generally contains three kinds of connections:
- **Hikari** (com.zaxxer:HikariCP)
- **MySQL** (mysql:mysql-connector-java)
- **SQLite** (org.xerial:sqlite-jdbc)

_(This list will be updated in the future)_

Based on this, at the moment it is possible to implement only one of the above types of connection.

---

First, let's implement a data class to initialize credentials:
```java
public static final ReconSqlCredentials DATABASE_CREDENTIALS = ReconSql.getInstance().createCredentials(
        3306, "localhost", "root", "", "test"
);
```

After that, we have the opportunity to call any of the predefined types of connection:
```java
HikariDatabaseConnection connection = ReconSql.getInstance().createHikariConnection(DATABASE_CREDENTIALS);
```
```java
MysqlDatabaseConnection connection = ReconSql.getInstance().createMysqlConnection(DATABASE_CREDENTIALS);
```

The **SQLite** connection type only needs a file to store for initialization:
```java
SqliteDatabaseConnection connection = ReconSql.getInstance().createSqliteConnection(new File("sqlite.db"));
```

After this procedure, the `connect()` method is called from the connection implementation:
```java
connection.connect();
```

---

# Listen an events of connection


Listening to any events is available from the implementation of `ReconSqlEventListener`

For example, let's create a class through the adapter of the interface given earlier:
```java
public class SQLEventHandler extends ReconSqlEventListenerAdapter {

    @Override
    public void onConnected(ReconSqlConnection connection) {
        connection.getLogger().info("Success connected to " + connection.getCredentials());
    }

    @Override
    public void onReconnect(ReconSqlConnection connection) {
        connection.getLogger().info("Try reconnect to " + connection.getCredentials());
    }

    @Override
    public void onDisconnect(ReconSqlConnection connection) {
        connection.getLogger().info(connection.getCredentials() + " was disconnected");
    }

    @Override
    public void onExecute(ReconSqlConnection connection, String sql) {
        connection.getLogger().info("Request sent: " + sql);
    }
}
```

The listener is initialized into the connection via a setter:
```java
connection.setEventHandler(new SQLEventHandler());
```

---