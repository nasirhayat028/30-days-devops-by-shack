# DAY - 03

## 1. Apache Tomcat

### What is Apache Tomcat?

Apache Tomcat is an open-source Java web server and Servlet container used to run Java-based web applications.

It supports Java technologies such as:
- Java Servlets
- JavaServer Pages (JSP)
- WebSocket

### How Apache Tomcat Works

1. A user sends an HTTP request through a browser.
2. The request reaches the Tomcat server.
3. Tomcat receives and processes the request.
4. If required, Tomcat executes the Java Servlet or JSP application.
5. The application generates a response.
6. Tomcat sends the HTTP response back to the browser.

**Basic Flow:**

Browser → HTTP Request → Apache Tomcat → Java Application → HTTP Response → Browser

---

## 2. Linux Commands

### Directory Management

| Command | Description |
|---|---|
| `mkdir` | Creates a directory. |
| `cd` | Changes the current directory. |
| `ls` | Lists files and directories. |
| `ls -lrt` | Lists files in long format, sorted by modification time, oldest first. |

### File Management

| Command | Description |
|---|---|
| `touch` | Creates an empty file or updates timestamps. |
| `cp` | Copies files or directories. |
| `wget` | Downloads files from the internet. |
| `rm -rf` | Forcefully removes files and directories recursively. |

### Linux File Permissions

Example:

```bash
-rw-rw-r--
```

Linux permissions are divided into three categories:

1. Owner
2. Group
3. Others

Each permission has a numeric value:

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

**Permission calculation:**

- Read + Write = 4 + 2 = 6
- Read + Execute = 4 + 1 = 5
- Read + Write + Execute = 4 + 2 + 1 = 7

Example:

```bash
-rw-rw-r--
```

- Owner: `rw-` = 6
- Group: `rw-` = 6
- Others: `r--` = 4

Therefore, the permission is **664**.

### chmod

`chmod` is used to change file and directory permissions.

Examples:

```bash
chmod 776 n.txt
chmod -R 777 nasir
```

- `chmod 776`: Changes permissions to 776.
- `-R`: Applies permissions recursively to a directory and its contents.
- `777`: Gives read, write and execute permissions to everyone.

**Important:** Giving everyone full permissions using `777` is generally unsafe. Use the minimum permissions required.

---

