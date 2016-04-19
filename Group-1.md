# Team members:

* Jimmy Hedström
* Pedram Shirinbolaghi
* Maximilian Kühl
* Aikaterini Sereti
* Jesper Karlberg
* Berima Andam
* Igor Vassilevski
* Workshop Supervisor: Terese Besker

# Links to repos: 
* GitHub: https://github.com/Pedram87/EDA397-Group1
* Trello: https://trello.com/b/MLxAOYO5/eda397-2016-group1
* Other:
* Group spokesperson (name and mail):Pedram Shirinbolaghi pedramshirin@hotmail.com

# Coding standards:
During the development the developers shall follow these coding standards:
[https://source.android.com/source/code-style.html](https://source.android.com/source/code-style.html)

# Architectural Design
![Context Diagram](http://userapan.myds.me/pair_programming_server/images/PairProgrammingApp_PackageDiagram.png)
* DB Component represents the MySQL database hosted on a private server
* Backend Component is all the backend code which is running PHP for communicating with the DB Component
* Authentication Component will take care of all the secure authentication with the Backend Component
* UI Component consists of all view for the app
* Task Manager Component is responsible for all communication between the UI and the Programming Functions
* Programming Function Component consist of the Timer and Line-note Components
* Timer Component will handle all the time taking features in the app
* Line-note Component will enable the user to pin-point certain locs and add comments to them

# Database Schema
The database will be divided into four tables where underline marks a key, while a right arrow denote a foreign key.
![ER-diagram](http://userapan.myds.me/pair_programming_server/images/ER-diagram.png)

    Users(_email_, nickname, password)

    Tasks(_task_id_, name, total_time)

    TaskAssign(_email_, _task_id_)
        email -> Users.email
        task_id -> Tasks.task_id

    Notes(_nodeid_, owner, task_id, file_name, line_no, comment)
        owner -> Users.email
        task_id -> Tasks.task_id