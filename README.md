# Student Notes App – Docker Volumes & Bind Mount Lab

This lab demonstrates how to run a Flask Student Notes application with MySQL using:

- Docker images
- Docker containers
- Docker custom networks
- Docker named volumes
- Docker bind mounts
- Container-to-container communication
- MySQL data persistence

---

# 1. Project Structure

```text
student-notes-app/
│
├── Dockerfile
├── README.md
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── volume/
    └── mysql/
```

---

# 2. Create Docker Network

Run:

```bash
docker network create student-notes-network
```

# Meaning:
Creates a custom Docker network named `student-notes-network`.

Here:

- `docker network create` creates a new Docker network.
- `student-notes-network` is the name of the network.
- The Flask and MySQL containers will use this network to communicate with each other.

---

# 3. Verify Docker Network

Run:

```bash
docker network ls
```

# Meaning:
Lists all Docker networks available on the system.

Here:

- `docker network ls` displays the Docker networks.
- You should see `student-notes-network` in the list.

---

# 4. Build the Flask Application Image

Run:

```bash
docker build -t student-notes-app .
```

# Meaning:
Builds a Docker image for the Flask application and names the image `student-notes-app`.

Here:

- `docker build` builds a Docker image.
- `-t student-notes-app` gives the image the name `student-notes-app`.
- `.` tells Docker to use the current directory as the build context.
- Docker reads the `Dockerfile` from the current directory.

---

# 5. Verify Docker Image

Run:

```bash
docker image ls
```

# Meaning:
Lists all Docker images stored locally.

Here:

- `docker image ls` displays available Docker images.
- You should see `student-notes-app`.
- The MySQL image may also appear after it is downloaded.

---

# 6. Pull MySQL Image

Run:

```bash
docker pull mysql:latest
```

# Meaning:
Downloads the latest MySQL Docker image from Docker Hub.

Here:

- `docker pull` downloads a Docker image.
- `mysql` is the official MySQL image.
- `latest` specifies the latest available version.

---

# 7. Run MySQL Using a Docker Named Volume

Run:

```bash
docker volume create student-notes-data
```

# Meaning:
Creates a Docker-managed named volume called `student-notes-data` for storing MySQL data.

Here:

- `docker volume create` creates a Docker volume.
- `student-notes-data` is the name of the volume.
- The volume allows MySQL data to survive even if the MySQL container is deleted.

---

# 8. Verify the Named Volume

Run:

```bash
docker volume ls
```

# Meaning:
Lists all Docker volumes available on the system.

Here:

- `docker volume ls` displays Docker volumes.
- You should see `student-notes-data`.

---

# 9. Start MySQL Container Using Named Volume

Run:

```bash
docker run -d --name student-notes-mysql --network student-notes-network -v student-notes-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Creates and runs a MySQL container named `student-notes-mysql`, connects it to the `student-notes-network`, mounts the `student-notes-data` Docker volume to MySQL's data directory, sets the root password to `root`, and creates the `student_notes` database.

Here:

- `docker run` creates and starts a new container.
- `-d` runs the container in detached/background mode.
- `--name student-notes-mysql` gives the MySQL container the name `student-notes-mysql`.
- `--network student-notes-network` connects MySQL to the custom Docker network.
- `-v student-notes-data:/var/lib/mysql` mounts the named volume to MySQL's data directory.
- `-e MYSQL_ROOT_PASSWORD=root` sets the MySQL root password to `root`.
- `-e MYSQL_DATABASE=student_notes` creates the `student_notes` database.
- `mysql:latest` tells Docker to use the latest MySQL image.

---

# 10. Check Running Containers

Run:

```bash
docker ps
```

# Meaning:
Displays the Docker containers that are currently running.

Here:

- `docker ps` shows running containers.
- You should see `student-notes-mysql`.

Expected:

```text
student-notes-mysql
```

---

# 11. Check MySQL Status

Run:

```bash
docker exec student-notes-mysql mysqladmin ping -u root -proot
```

# Meaning:
Executes the MySQL `mysqladmin ping` command inside the `student-notes-mysql` container to check whether MySQL is running.

Here:

- `docker exec` executes a command inside an existing container.
- `student-notes-mysql` is the container name.
- `mysqladmin ping` checks whether MySQL is responding.
- `-u root` connects using the MySQL root user.
- `-proot` provides the MySQL root password.

Expected output:

```text
mysqld is alive
```

---

# 12. Create Notes Table

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "CREATE TABLE notes (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(255) NOT NULL, content TEXT NOT NULL);"
```

# Meaning:
Executes a MySQL command inside the `student-notes-mysql` container and creates a `notes` table inside the `student_notes` database.

Here:

- `docker exec` executes a command inside the MySQL container.
- `student-notes-mysql` is the MySQL container.
- `mysql` starts the MySQL client.
- `-u root` uses the MySQL root user.
- `-proot` provides the root password.
- `student_notes` selects the database.
- `-e` executes the SQL command.
- `CREATE TABLE notes` creates the `notes` table.
- `id INT AUTO_INCREMENT PRIMARY KEY` creates an automatically increasing ID.
- `title VARCHAR(255)` stores the note title.
- `content TEXT` stores the note content.

---

# 13. Insert Test Note

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "INSERT INTO notes (title,content) VALUES ('Docker Volume Test','This note is stored using a Docker named volume.');"
```

# Meaning:
Inserts a test note into the `notes` table to verify that MySQL data is being stored in the Docker named volume.

Here:

- `docker exec` executes the command inside the MySQL container.
- `student-notes-mysql` is the container name.
- `mysql -u root -proot` connects to MySQL.
- `student_notes` selects the database.
- `-e` executes the SQL command.
- `INSERT INTO notes` adds a new note.
- `title` stores the note title.
- `content` stores the note content.

---

# 14. Display the Notes

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"
```

# Meaning:
Displays all records stored in the `notes` table.

Here:

- `docker exec` executes the command inside the MySQL container.
- `student-notes-mysql` is the container name.
- `mysql -u root -proot` connects to MySQL.
- `student_notes` selects the database.
- `-e` executes the SQL command.
- `SELECT * FROM notes` displays all columns and records from the `notes` table.

Expected:

```text
id    title                 content
1     Docker Volume Test    This note is stored using a Docker named volume.
```

---

# 15. Test Named Volume Persistence

Remove the MySQL container:

```bash
docker rm -f student-notes-mysql
```

# Meaning:
Forcefully removes the `student-notes-mysql` container.

Here:

- `docker rm` removes a Docker container.
- `-f` forcefully removes the running container.
- `student-notes-mysql` is the container being removed.
- The `student-notes-data` named volume is NOT removed.

---

# 16. Recreate MySQL Using the Same Named Volume

Run:

```bash
docker run -d --name student-notes-mysql --network student-notes-network -v student-notes-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Creates a new MySQL container using the same `student-notes-data` named volume.

Here:

- `-d` runs the container in the background.
- `--name student-notes-mysql` gives the container its name.
- `--network student-notes-network` connects MySQL to the Docker network.
- `-v student-notes-data:/var/lib/mysql` reconnects the existing named volume.
- `-e MYSQL_ROOT_PASSWORD=root` provides the MySQL root password.
- `-e MYSQL_DATABASE=student_notes` specifies the database.
- `mysql:latest` uses the MySQL image.

The important point is that the container is new, but the volume is the same.

---

# 17. Verify Named Volume Data

Wait for MySQL to start, then run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"
```

# Meaning:
Checks whether the note still exists after deleting and recreating the MySQL container.

If the previous note is displayed, named volume persistence is successfully verified.

---

# 18. Run the Flask Application

Run:

```bash
docker run -d --name student-notes-app --network student-notes-network -p 5000:5000 student-notes-app:latest
```

# Meaning:
Creates and runs the Flask application container named `student-notes-app`, connects it to the `student-notes-network`, maps port `5000` on the host to port `5000` inside the container, and uses the `student-notes-app:latest` image.

Here:

- `docker run` creates and starts a container.
- `-d` runs the Flask container in the background.
- `--name student-notes-app` gives the Flask container the name `student-notes-app`.
- `--network student-notes-network` connects Flask to the same network as MySQL.
- `-p 5000:5000` maps host port `5000` to container port `5000`.
- `student-notes-app:latest` uses the latest version of the Flask application image.

The application can now be opened at:

```text
http://localhost:5000
```

---

# 19. How Flask Connects to MySQL

The Flask application uses the MySQL container name as the database host.

In `app.py`:

```python
def get_db():
    return mysql.connector.connect(
        host="student-notes-mysql",
        user="root",
        password="root",
        database="student_notes"
    )
```

# Meaning:
Flask connects to the MySQL container through the Docker network.

Here:

- `host="student-notes-mysql"` tells Flask to connect to the MySQL container using its Docker container name.
- `user="root"` uses the MySQL root user.
- `password="root"` provides the MySQL root password.
- `database="student_notes"` tells Flask to use the `student_notes` database.

Because both containers are connected to:

```text
student-notes-network
```

Flask can connect to MySQL using:

```text
student-notes-mysql
```

You should NOT use:

```text
localhost
```

because `localhost` inside the Flask container refers to the Flask container itself, not the MySQL container.

---

# 20. Check Both Containers

Run:

```bash
docker ps
```

# Meaning:
Displays the currently running Docker containers.

Expected containers:

```text
student-notes-app
student-notes-mysql
```

---

# 21. Docker Bind Mount

A bind mount stores data directly in a folder on the host machine.

Create the host directory:

```bash
mkdir -p volume/mysql
```

# Meaning:
Creates the `volume/mysql` directory on the host machine.

Here:

- `mkdir` creates a directory.
- `-p` creates the directory if it does not already exist.
- `volume/mysql` is the host directory where MySQL database files will be stored.

---

# 22. Remove the Previous MySQL Container

Before starting the bind mount test, remove the existing MySQL container:

```bash
docker rm -f student-notes-mysql
```

# Meaning:
Forcefully removes the current MySQL container.

Here:

- `docker rm` removes a container.
- `-f` forcefully removes the container.
- `student-notes-mysql` is the container name.
- The host `volume/mysql` directory remains on the computer.

---

# 23. Run MySQL Using a Bind Mount

On Git Bash / Windows, run:

```bash
MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Creates and runs a MySQL container using the Windows host folder `volume/mysql` as a bind mount for MySQL's `/var/lib/mysql` directory.

Here:

- `MSYS_NO_PATHCONV=1` prevents Git Bash from incorrectly converting the Windows path.
- `docker run` creates and starts the MySQL container.
- `-d` runs the container in the background.
- `--name student-notes-mysql` gives the container the name `student-notes-mysql`.
- `--network student-notes-network` connects MySQL to the Docker network.
- `-v "C:/Users/jyoti/.../volume/mysql:/var/lib/mysql"` creates the bind mount.
- The part before `:` is the host directory.
- The part after `:` is the container directory.
- `/var/lib/mysql` is where MySQL stores its database files.
- `-e MYSQL_ROOT_PASSWORD=root` sets the MySQL root password.
- `-e MYSQL_DATABASE=student_notes` creates the `student_notes` database.
- `mysql:latest` uses the latest MySQL image.

The bind mount works like this:

```text
Windows Host
     |
     | volume/mysql/
     |
     v
Docker Container
     |
     | /var/lib/mysql
     |
     v
MySQL Database
```

---

# 24. Verify the Bind Mount

Run:

```bash
docker inspect student-notes-mysql --format '{{json .Mounts}}'
```

# Meaning:
Displays the storage mounts attached to the `student-notes-mysql` container.

Here:

- `docker inspect` displays detailed container information.
- `student-notes-mysql` is the container name.
- `--format` controls how the information is displayed.
- `.Mounts` displays the container's mounted storage.

The output should contain:

```text
"Type":"bind"
```

and:

```text
"Destination":"/var/lib/mysql"
```

This confirms that the MySQL container is using a bind mount.

---

# 25. Check MySQL Status

Run:

```bash
docker exec student-notes-mysql mysqladmin ping -u root -proot
```

# Meaning:
Checks whether MySQL is running inside the MySQL container.

Here:

- `docker exec` runs a command inside the container.
- `student-notes-mysql` is the container name.
- `mysqladmin ping` checks MySQL availability.
- `-u root` uses the root user.
- `-proot` provides the root password.

Expected:

```text
mysqld is alive
```

---

# 26. Create Notes Table for Bind Mount Test

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "CREATE TABLE notes (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(255) NOT NULL, content TEXT NOT NULL);"
```

# Meaning:
Creates the `notes` table inside the `student_notes` database.

Here:

- `docker exec` executes a command inside the MySQL container.
- `student-notes-mysql` is the MySQL container.
- `mysql` starts the MySQL client.
- `-u root` uses the root user.
- `-proot` provides the password.
- `student_notes` selects the database.
- `-e` executes the SQL command.
- `CREATE TABLE notes` creates the notes table.

---

# 27. Insert Bind Mount Test Data

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "INSERT INTO notes (title,content) VALUES ('Bind Mount Test','This data is stored using a Docker bind mount.');"
```

# Meaning:
Inserts a test note into MySQL so that bind mount persistence can be tested.

Here:

- `docker exec` executes the command inside the MySQL container.
- `student-notes-mysql` is the container name.
- `mysql -u root -proot` connects to MySQL.
- `student_notes` selects the database.
- `-e` executes the SQL command.
- `INSERT INTO notes` adds the test note.

---

# 28. Verify Bind Mount Data

Run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"
```

# Meaning:
Displays the data stored in the `notes` table.

Expected:

```text
id    title              content
1     Bind Mount Test    This data is stored using a Docker bind mount.
```

---

# 29. Check MySQL Files on the Host

Run:

```bash
ls -lah volume/mysql
```

# Meaning:
Lists the MySQL database files stored directly inside the host's `volume/mysql` directory.

You should see files and directories similar to:

```text
ibdata1
mysql.ibd
student_notes/
undo_001
undo_002
```

This proves that MySQL database files are being stored in the host directory.

---

# 30. Test Bind Mount Persistence

Remove the MySQL container:

```bash
docker rm -f student-notes-mysql
```

# Meaning:
Removes the MySQL container while keeping the host `volume/mysql` directory and its database files.

---

# 31. Recreate MySQL Using the Same Bind Mount

Run:

```bash
MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Creates a new MySQL container and connects the same host directory to `/var/lib/mysql`.

Here:

- `MSYS_NO_PATHCONV=1` prevents Git Bash path conversion.
- `-d` runs the container in the background.
- `--name student-notes-mysql` gives the new container the same name.
- `--network student-notes-network` connects it to the Docker network.
- `-v "C:/Users/jyoti/.../volume/mysql:/var/lib/mysql"` reconnects the existing host directory.
- `-e MYSQL_ROOT_PASSWORD=root` provides the MySQL root password.
- `-e MYSQL_DATABASE=student_notes` specifies the database.
- `mysql:latest` uses the MySQL image.

The important point is:

```text
Container deleted
       ↓
Host data remains
       ↓
New container created
       ↓
Same host directory mounted
       ↓
Old MySQL data is available
```

---

# 32. Verify Bind Mount Persistence

Wait for MySQL to become ready, then run:

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"
```

# Meaning:
Checks whether the note is still available after deleting and recreating the MySQL container.

Expected:

```text
id    title              content
1     Bind Mount Test    This data is stored using a Docker bind mount.
```

If the note is still displayed, bind mount persistence has been successfully verified.

---

# 33. Verify the Bind Mount Again

Run:

```bash
docker inspect student-notes-mysql --format '{{json .Mounts}}'
```

# Meaning:
Checks that the recreated MySQL container is still using the host directory as a bind mount.

Expected:

```text
"Type":"bind"
```

and:

```text
"Destination":"/var/lib/mysql"
```

---

# 34. Final Check of Running Containers

Run:

```bash
docker ps
```

# Meaning:
Displays all currently running containers.

Expected:

```text
student-notes-app
student-notes-mysql
```

---

# 35. Check Docker Network

Run:

```bash
docker network inspect student-notes-network
```

# Meaning:
Displays detailed information about the `student-notes-network` network.

Here:

- `docker network inspect` displays detailed network information.
- `student-notes-network` is the network being inspected.
- The output should show both `student-notes-app` and `student-notes-mysql` connected to the network.

---

# 36. Check Docker Volume

For the named volume test, run:

```bash
docker volume inspect student-notes-data
```

# Meaning:
Displays detailed information about the `student-notes-data` Docker named volume.

Here:

- `docker volume inspect` displays volume information.
- `student-notes-data` is the named volume.
- Docker manages the physical storage location of this volume.

---

# 37. View MySQL Container Logs

Run:

```bash
docker logs student-notes-mysql
```

# Meaning:
Displays the logs generated by the MySQL container.

Here:

- `docker logs` displays container logs.
- `student-notes-mysql` is the container name.
- The logs can be used to check whether MySQL started successfully.

---

# 38. View Flask Container Logs

Run:

```bash
docker logs student-notes-app
```

# Meaning:
Displays the logs generated by the Flask application container.

Here:

- `docker logs` displays application logs.
- `student-notes-app` is the Flask container name.
- The logs can be used to check whether Flask started successfully.

---

# 39. Named Volume vs Bind Mount

## Named Volume

Command:

```bash
docker run -d --name student-notes-mysql --network student-notes-network -v student-notes-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Stores MySQL data in a Docker-managed named volume called `student-notes-data`.

Here:

```text
Docker
   |
   └── student-notes-data
             |
             v
      /var/lib/mysql
             |
             v
       MySQL Container
```

Docker manages the physical storage location.

---

## Bind Mount

Command:

```bash
MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

# Meaning:
Stores MySQL data directly in a specific folder on the Windows host machine.

Here:

```text
Windows Host
     |
     └── volume/mysql/
             |
             | Bind Mount
             ↓
       /var/lib/mysql
             |
             ↓
       MySQL Container
```

The host controls the physical storage location.

---

# 40. Important Docker Commands

## List Running Containers

```bash
docker ps
```

# Meaning:
Displays currently running containers.

---

## List All Containers

```bash
docker ps -a
```

# Meaning:
Displays all Docker containers, including stopped containers.

---

## List Docker Images

```bash
docker image ls
```

# Meaning:
Displays Docker images stored locally.

---

## List Docker Volumes

```bash
docker volume ls
```

# Meaning:
Displays Docker named volumes.

---

## List Docker Networks

```bash
docker network ls
```

# Meaning:
Displays Docker networks.

---

## Remove MySQL Container

```bash
docker rm -f student-notes-mysql
```

# Meaning:
Forcefully removes the MySQL container.

---

## Execute a MySQL Command Inside the Container

```bash
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"
```

# Meaning:
Runs a MySQL SQL command inside the `student-notes-mysql` container and displays the notes stored in the `student_notes` database.

---

## View MySQL Logs

```bash
docker logs student-notes-mysql
```

# Meaning:
Displays logs generated by the MySQL container.

---

## Inspect MySQL Container

```bash
docker inspect student-notes-mysql
```

# Meaning:
Displays detailed configuration information about the MySQL container.

---

# 41. Final Architecture

```text
                         Browser
                            |
                            | http://localhost:5000
                            |
                            v
                 +----------------------+
                 |  student-notes-app   |
                 |       Flask          |
                 |      Port 5000       |
                 +----------+-----------+
                            |
                            |
                            | student-notes-network
                            |
                            v
                 +----------------------+
                 | student-notes-mysql  |
                 |        MySQL          |
                 |       Port 3306       |
                 +----------+-----------+
                            |
                            |
                     Bind Mount
                            |
                            v
                 +----------------------+
                 |     volume/mysql/    |
                 |    Windows Host      |
                 +----------------------+
```

---

# 42. Final Configuration

| Component | Value |
|---|---|
| Flask container | `student-notes-app` |
| MySQL container | `student-notes-mysql` |
| Docker network | `student-notes-network` |
| Flask image | `student-notes-app:latest` |
| MySQL image | `mysql:latest` |
| Flask port | `5000` |
| MySQL port | `3306` |
| Database | `student_notes` |
| Table | `notes` |
| Named volume | `student-notes-data` |
| Bind mount source | `volume/mysql` |
| Bind mount destination | `/var/lib/mysql` |

---

# 43. Final Result

This lab successfully demonstrates:

- Docker image creation
- Flask application containerization
- MySQL containerization
- Docker custom network
- Container-to-container communication
- Docker named volumes
- Docker bind mounts
- MySQL database storage
- MySQL data persistence
- Container deletion and recreation
- Database data recovery
- Host-based MySQL storage using bind mounts

The final working setup is:

```text
student-notes-app
        |
        | student-notes-network
        |
        v
student-notes-mysql
        |
        | bind mount
        v
volume/mysql/
```

The important persistence concept is:

```text
Container can be deleted
        |
        v
Storage remains
        |
        v
New container uses the same storage
        |
        v
Database data is recovered
```

---

# 44. Important Note for Windows Git Bash

When using a Windows host path with Git Bash, use:

```bash
MSYS_NO_PATHCONV=1
```

For example:

```bash
MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest
```

This prevents Git Bash from incorrectly converting the Windows path.

For this project, the correct bind mount should appear in:

```bash
docker inspect student-notes-mysql --format '{{json .Mounts}}'
```

as:

```text
"Type":"bind"
```

and:

```text
"Destination":"/var/lib/mysql"
```

---

# 45. Conclusion

The Student Notes application uses Flask and MySQL running in separate Docker containers.

Both containers communicate through:

```text
student-notes-network
```

MySQL stores its database files using persistent storage.

The named volume approach uses:

```text
student-notes-data:/var/lib/mysql
```

The bind mount approach uses:

```text
volume/mysql:/var/lib/mysql
```

The bind mount allows the MySQL database files to be directly visible on the Windows host inside:

```text
volume/mysql/
```

Therefore, deleting the MySQL container does not delete the database data stored in the bind-mounted host directory.