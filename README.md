# Student Notes App – Docker Volumes & Bind Mount Lab


This lab demonstrates how to run a Flask application with MySQL using Docker, a custom Docker network, a named volume, and a bind mount.


---


## Project Structure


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
1. Docker Network

Create a custom Docker network:

docker network create student-notes-network


# Meaning: Creates a custom Docker bridge network named student-notes-network.
Here:
docker network create creates a new Docker network.
student-notes-network is the name of the network.
Both Flask and MySQL containers will use this network so they can communicate with each other.

Verify the network:

docker network ls


# Meaning: Lists all Docker networks available on the system.
2. Docker Named Volume

Create a Docker named volume:

docker volume create student-notes-data


# Meaning: Creates a Docker named volume called student-notes-data for persistent MySQL data.

Verify the volume:

docker volume ls


# Meaning: Lists all Docker volumes available on the system.
3. Run MySQL Using a Named Volume
docker run -d --name student-notes-mysql --network student-notes-network -v student-notes-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest


# Meaning: Creates and runs a MySQL container named student-notes-mysql, connects it to the student-notes-network, mounts the student-notes-data volume to /var/lib/mysql for persistent database storage, sets the root password to root, and creates the student_notes database.
Here:
-d runs the container in detached/background mode.
--name student-notes-mysql gives the MySQL container the name student-notes-mysql.
--network student-notes-network connects MySQL to the student-notes-network.
-v student-notes-data:/var/lib/mysql mounts the Docker named volume to MySQL's data directory.
-e MYSQL_ROOT_PASSWORD=root sets the MySQL root password to root.
-e MYSQL_DATABASE=student_notes creates the student_notes database.
mysql:latest uses the latest MySQL image.
4. Check MySQL Container
docker ps


# Meaning: Displays the currently running Docker containers.

Expected containers will include:

student-notes-mysql
5. Check MySQL Status
docker exec student-notes-mysql mysqladmin ping -u root -proot


# Meaning: Executes the mysqladmin ping command inside the student-notes-mysql container to check whether the MySQL server is running.

Expected output:

mysqld is alive
Here:
docker exec runs a command inside an existing container.
student-notes-mysql is the container name.
mysqladmin ping checks whether MySQL is responding.
-u root uses the MySQL root user.
-proot provides the root password.
6. Create the Notes Table
docker exec student-notes-mysql mysql -u root -proot student_notes -e "CREATE TABLE notes (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(255) NOT NULL, content TEXT NOT NULL);"


# Meaning: Executes a MySQL command inside the container and creates the notes table inside the student_notes database.
Here:
mysql -u root -proot connects to MySQL using the root user and password.
student_notes selects the database.
-e executes the SQL command directly.
CREATE TABLE notes creates the notes table.
7. Insert Test Data
docker exec student-notes-mysql mysql -u root -proot student_notes -e "INSERT INTO notes (title,content) VALUES ('Docker Volume Test','This note is stored in MySQL using a Docker named volume.');"


# Meaning: Inserts a test note into the notes table to verify that the MySQL named volume is working.
8. Check the Data
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"


# Meaning: Displays all records stored in the notes table.
9. Test Named Volume Persistence

Remove the MySQL container:

docker rm -f student-notes-mysql


# Meaning: Forcefully removes the student-notes-mysql container.

Run MySQL again using the same named volume:

docker run -d --name student-notes-mysql --network student-notes-network -v student-notes-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest


# Meaning: Creates a new MySQL container using the same student-notes-data volume, allowing the previously stored database data to be reused.

Check the data:

docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"


# Meaning: Checks whether the note still exists after the MySQL container was deleted and recreated.

If the previous note is still present, named volume persistence is verified.

10. Build the Flask Application Image

Build the Docker image:

docker build -t student-notes-app .


# Meaning: Builds a Docker image named student-notes-app using the Dockerfile in the current directory.
Here:
docker build builds a Docker image.
-t student-notes-app gives the image the name student-notes-app.
. tells Docker to use the current directory as the build context.

Check the image:

docker image ls


# Meaning: Lists all Docker images available on the system.
11. Run the Flask Application
docker run -d --name student-notes-app --network student-notes-network -p 5000:5000 student-notes-app:latest


# Meaning: Creates and runs the Flask application container named student-notes-app, connects it to the student-notes-network, maps port 5000 on the host to port 5000 inside the container, and uses the student-notes-app image.
Here:
-d runs the Flask container in the background.
--name student-notes-app gives the Flask container the name student-notes-app.
--network student-notes-network connects Flask to the same network as MySQL.
-p 5000:5000 maps host port 5000 to container port 5000.
student-notes-app:latest uses the latest version of the application image.

The application can now be accessed at:

http://localhost:5000
12. How Flask Connects to MySQL

In app.py:

def get_db():
    return mysql.connector.connect(
        host="student-notes-mysql",
        user="root",
        password="root",
        database="student_notes"
    )
Here:
host="student-notes-mysql" tells Flask to connect to the MySQL container using its Docker container name.
user="root" uses the MySQL root user.
password="root" provides the MySQL root password.
database="student_notes" tells Flask to use the student_notes database.

Because both containers are connected to:

student-notes-network

Flask can communicate with MySQL using:

student-notes-mysql

instead of using localhost.

13. Docker Bind Mount

Create the host directory:

mkdir -p volume/mysql


# Meaning: Creates the volume/mysql directory on the host machine where MySQL database files will be stored.
14. Run MySQL Using a Bind Mount

On Git Bash / Windows, use:

MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest


# Meaning: Creates and runs a MySQL container named student-notes-mysql, connects it to the student-notes-network, bind-mounts the host volume/mysql folder to /var/lib/mysql for persistent storage, sets the root password to root, and creates the student_notes database.
Here:
MSYS_NO_PATHCONV=1 prevents Git Bash from changing the Windows path.
-d runs the container in the background.
--name student-notes-mysql gives the container its name.
--network student-notes-network connects MySQL to the custom network.
-v "C:/Users/jyoti/.../volume/mysql:/var/lib/mysql" bind-mounts the host folder to MySQL's data directory.
-e MYSQL_ROOT_PASSWORD=root sets the MySQL root password.
-e MYSQL_DATABASE=student_notes creates the student_notes database.
mysql:latest uses the MySQL image.

The bind mount works like this:

Host machine
    |
    | volume/mysql/
    |
    ↓
Container
    |
    | /var/lib/mysql
    |
    ↓
MySQL database
15. Verify the Bind Mount
docker inspect student-notes-mysql --format '{{json .Mounts}}'


# Meaning: Displays the storage mounts attached to the student-notes-mysql container.

The output should contain:

"Type":"bind"

and:

"Destination":"/var/lib/mysql"
Here:
Type: bind means the container is using a bind mount.
Source is the folder on the host.
Destination is the folder inside the container.
/var/lib/mysql is where MySQL stores its database files.
16. Check MySQL After Bind Mount
docker exec student-notes-mysql mysqladmin ping -u root -proot


# Meaning: Checks whether the MySQL server inside the container is running and accepting connections.

Expected:

mysqld is alive
17. Create the Notes Table for Bind Mount Test
docker exec student-notes-mysql mysql -u root -proot student_notes -e "CREATE TABLE notes (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(255) NOT NULL, content TEXT NOT NULL);"


# Meaning: Creates the notes table inside the student_notes database for the bind mount persistence test.
18. Insert Bind Mount Test Data
docker exec student-notes-mysql mysql -u root -proot student_notes -e "INSERT INTO notes (title,content) VALUES ('Bind Mount Test','This data is stored using a Docker bind mount.');"


# Meaning: Inserts a test note into MySQL so that bind mount persistence can be tested.
19. Verify Bind Mount Data
docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"


# Meaning: Displays the notes stored in the MySQL database.

Expected:

id    title              content
1     Bind Mount Test    This data is stored using a Docker bind mount.
20. Check MySQL Files on the Host
ls -lah volume/mysql


# Meaning: Lists the MySQL database files stored in the host's volume/mysql directory.

You should see files and directories such as:

ibdata1
mysql.ibd
student_notes/
undo_001
undo_002

This proves that MySQL data is being stored directly in the host folder.

21. Test Bind Mount Persistence

Remove the MySQL container:

docker rm -f student-notes-mysql


# Meaning: Forcefully removes the MySQL container while keeping the host volume/mysql directory.

Run MySQL again using the same bind mount:

MSYS_NO_PATHCONV=1 docker run -d --name student-notes-mysql --network student-notes-network -v "C:/Users/jyoti/Desktop/Docker_lab/student-notes-volume-lab/student-notes-app/volume/mysql:/var/lib/mysql" -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=student_notes mysql:latest


# Meaning: Creates a new MySQL container using the same host directory, so the existing MySQL data can be loaded again.

Wait for MySQL to start, then check:

docker exec student-notes-mysql mysql -u root -proot student_notes -e "SELECT * FROM notes;"


# Meaning: Checks whether the note is still available after the MySQL container was deleted and recreated.

Expected:

id    title              content
1     Bind Mount Test    This data is stored using a Docker bind mount.

If the data is still present, bind mount persistence is successfully verified.

22. Final Running Containers

Check the containers:

docker ps


# Meaning: Displays the currently running Flask and MySQL containers.

Expected:

student-notes-app
student-notes-mysql
23. Final Architecture
                         Browser
                            |
                            | localhost:5000
                            |
                            v
                 +----------------------+
                 |  student-notes-app   |
                 |       Flask          |
                 |      Port 5000       |
                 +----------+-----------+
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
                            | Bind Mount
                            |
                            v
                 +----------------------+
                 |     volume/mysql/    |
                 |    Host Directory    |
                 +----------------------+
24. Named Volume vs Bind Mount
Named Volume
-v student-notes-data:/var/lib/mysql


# Meaning: Stores MySQL data in a Docker-managed named volume called student-notes-data.

Docker manages the storage location.

Docker
  |
  └── student-notes-data
          |
          └── /var/lib/mysql
Bind Mount
-v "C:/Users/jyoti/.../volume/mysql:/var/lib/mysql"


# Meaning: Stores MySQL data directly in the specified host folder and makes that folder available inside the container at /var/lib/mysql.

The host controls the storage location.

Host
  |
  └── volume/mysql/
          |
          | Bind Mount
          ↓
    /var/lib/mysql
          |
      MySQL Container
25. Important Docker Commands Used
List containers
docker ps


# Meaning: Shows currently running containers.
List all containers
docker ps -a


# Meaning: Shows all containers, including stopped containers.
List images
docker image ls


# Meaning: Shows all Docker images stored locally.
List volumes
docker volume ls


# Meaning: Shows all Docker volumes.
List networks
docker network ls


# Meaning: Shows all Docker networks.
Remove a container
docker rm -f student-notes-mysql


# Meaning: Forcefully removes the student-notes-mysql container.
Execute a command inside a container
docker exec student-notes-mysql COMMAND


# Meaning: Runs the specified command inside the student-notes-mysql container.
View container logs
docker logs student-notes-mysql


# Meaning: Displays the logs generated by the student-notes-mysql container.
Inspect a container
docker inspect student-notes-mysql


# Meaning: Displays detailed configuration and runtime information about the container.
26. Final Configuration
Component	Value
Flask container	student-notes-app
MySQL container	student-notes-mysql
Docker network	student-notes-network
Flask image	student-notes-app:latest
MySQL image	mysql:latest
Flask port	5000
MySQL port	3306
Database	student_notes
Table	notes
Named volume	student-notes-data
Bind mount source	volume/mysql
Bind mount destination	/var/lib/mysql
27. Final Result

The lab successfully demonstrates:

Docker image creation
Flask application containerization
MySQL containerization
Docker custom network
Container-to-container communication
Docker named volume
Docker bind mount
MySQL data persistence
Container deletion and recreation
Database data recovery after container recreation

The final working setup is:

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