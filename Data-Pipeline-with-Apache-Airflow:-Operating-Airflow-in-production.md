Environment variable (AIRFLOW__[SECTION]__[KEY])
Command environment variable (AIRFLOW__[SECTION]__[KEY]_CMD)
In airflow.cfg
Command in airflow.cfg
Default value

Whenever referring to configuration options, we will demonstrate option 1. For example, take the configuration item web_server_port in the webserver section. This will be demonstrated as AIRFLOW__WEBSERVER__WEB_SERVER_PORT.

### Airflow architectures
Webserver
Scheduler
Database

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-1.png)
The webserver and scheduler are both Airflow processes. The database is a separate service you have to provide to Airflow for storing metadata from the webserver and scheduler. A folder with DAG definitions must be accessible by the scheduler.

In Airflow 1, the DAG files must be accessible to both the webserver and scheduler. This complicates deployment because sharing files between multiple machines or processes is not a trivial task.

In Airflow 2, DAGs are written in a serialized format in the database. The webserver reads this serialized format from the database and does not require access to the DAG files.

Serialization of DAGs has been possible since Airflow 1.10.10, although it is optional. To enable DAG serialization in Airflow 1 (≥1.10.10 only), you must configure the following:

AIRFLOW__CORE__STORE_DAG_CODE=True
AIRFLOW__CORE__STORE_SERIALIZED_DAGS=True

The webserver’s responsibility is to visually display information about the current status of the pipelines and allow the user to perform certain actions, such as triggering a DAG.

The scheduler’s responsibility is twofold:

Parse DAG files (i.e., read DAG files, extract bits and pieces, and store these in the metastore).
Determine tasks to run and place these tasks on a queue.

In Airflow, the different execution modes are configured by the type of executor. At the time of writing, there are four types of executors:

SequentialExecutor (default)
LocalExecutor
CeleryExecutor
KubernetesExecutor

The type of executor is configurable by setting AIRFLOW__CORE__EXECUTOR to one of the executor types from the list (table 12.1). Let’s look at how these four executors operate internally.

|Executor|Distributed |Ease of installation|Good fit|
| --- | --- | ---| ---|
|SequentialExecutor|No|Very easy|Demoing/testing|
|LocalExecutor|No|Easy|When running on a single machine is good enough|
|CeleryExecutor|Yes|Moderate|If you need to scale out over multiple machines|
|KubernetesExecutor|Yes|Complex|When you’re familiar with Kubernetes and prefer a containerized setup|

#### Which executor is right for me
The SequentialExecutor is the simplest and the one you get automatically with Airflow. As the name implies, it runs tasks sequentially. It is mainly used for testing and demo purposes and will run tasks rather slowly. It will only operate on a single machine.

The next step, while remaining on a single machine, is the LocalExecutor, which is not limited to a single task at a time but can run multiple tasks in parallel. Internally, it registers tasks to execute in a Python FIFO (first in, first out) queue, which worker processes read and execute. By default, the LocalExecutor can run up to 32 parallel processes (this number is configurable).

If you want to distribute your workloads over multiple machines, you have two options: the CeleryExecutor and the KubernetesExecutor. Distributing work over multiple machines can be done for various reasons: you’re hitting the resource limits of a single machine, you want redundancy by running jobs on multiple machines, or you simply want to run workloads faster by distributing the work across multiple machines.

The CeleryExecutor internally applies Celery (http://www.celeryproject.org) as the mechanism for queueing tasks to run, and workers read and process tasks from the queue. From a user’s perspective, it works the same as the LocalExecutor by sending tasks to a queue, and workers read tasks to process from the queue. However, the main difference is that all components can run on different machines, spreading the workload. Currently, Celery supports RabbitMQ , Redis, and AWS SQS for the queuing mechanism (called the broker in Celery terms). Celery also comes with a monitoring tool named Flower for inspecting the state of the Celery system. Celery is a Python library and thus nicely integrates with Airflow. For example, the CLI command airflow celery worker will actually start a Celery worker. The only real external dependency for this setup is the queuing mechanism.

Lastly, the KubernetesExecutor, as the name implies, runs workloads on Kubernetes (https://kubernetes.io). It requires the setup and configuration of a Kubernetes cluster on which to run Airflow, and the executor integrates with the Kubernetes APIs for distributing Airflow tasks. Kubernetes is the de facto solution for running containerized workloads, which implies every task in an Airflow DAG is run in a Kubernetes pod. Kubernetes is highly configurable and scalable and is often already in use within an organization; therefore, many happily use Kubernetes in combination with Airflow.

#### Configuring a metasotre for Airflow
Everything that happens in Airflow is registered in a database, which we also refer to as the metastore in Airflow. A workflow script consists of several components, which the scheduler interprets and stores in the metastore. Airflow performs all database operations with the help of SQLAlchemy, a Python ORM (object relational mapper) framework, for conveniently writing Python objects directly to a database without having to manually write out SQL queries. As a result of using SQLAlchemy internally, only databases supported by it are also supported by Airflow. From all supported databases, Airflow recommends using PostgreSQL or MySQL. SQLite is also supported, but only in combination with the SequentialExecutor as it does not support concurrent writes and is therefore not suitable for a production system. It is, however, very convenient for testing and development purposes due to its easy setup.

Without any configuration, running airflow db init creates a SQLite database in $AIRFLOW_HOME/airflow.db. In case you want to set up a production system and go with MySQL or Postgres, you must first create the database separately. Next, you must point Airflow to the database by setting AIRFLOW__CORE__SQL_ALCHEMY_CONN.

The value of this configuration item should be given in URI format (protocol: //[username:password@]host[:port]/path). See the following examples:

MySQL: mysql://username:password@localhost:3306/airflow
PostgreSQL: postgres://username:password@localhost:5432/airflow

The Airflow CLI provides three commands for configuring the database:

airflow db init: Create the Airflow database schema on an empty database.
airflow db reset: Wipe any existing database and create a new, empty, database. This is a destructive operation!
airflow db upgrade: Apply missing database schema upgrades (if you’ve upgraded the Airflow version) to the database. Running db upgrade on an already upgraded database schema will result in no action and is therefore safe to execute multiple times. In the case no database has been initialized, the effect will be the same as db init. Note, however, that it does not create default connections as db init does.

```
$ airflow db init
DB: sqlite:////home/airflow/airflow.db
[2020-03-20 08:39:17,456] {db.py:368} INFO - Creating tables
INFO [alembic.runtime.migration] Context impl SQLiteImpl.
INFO [alembic.runtime.migration] Will assume non-transactional DDL.
... Running upgrade  -> e3a246e0dc1, current schema
... Running upgrade e3a246e0dc1 -> 1507a7289a2f, create is_encrypted
...
```
What you see is the output of Alembic, another Python database framework, for scripting database migrations. Each line in listing 12.1 is the output of one single database migration. If you upgrade to a newer Airflow version that contains database migrations (whether or not a new version contains database upgrades is listed in the release notes), you must also upgrade the corresponding database. Running airflow db upgrade will check at which migration step your current database lives and apply the migration steps that were added in the new release.

At this stage, you have a fully functional Airflow database and can run airflow webserver and airflow scheduler. When opening the webserver on http:/ /localhost:8080, you will see many example_* DAGs and connections.
These examples might come in handy during development but are likely not desirable for a production system. You can exclude example DAGs by setting AIRFLOW__ CORE__LOAD_EXAMPLES=False.

However, upon restarting the scheduler and webserver, you will probably be surprised to still see the DAGs and connections. The reason is that setting load_examples to False tells Airflow to not load example DAGs (does not apply to connections!), and Airflow will not reload them. However, already loaded DAGs remain in the database and are not deleted. The same behavior applies to default connections, which can be excluded by setting AIRFLOW__CORE__LOAD_DEFAULT_CONNECTIONS=False.

With this in mind, a “clean” (i.e., no examples) database is achieved by the completing the following steps:

Install Airflow.
Set AIRFLOW__CORE__LOAD_EXAMPLES=False.
Set AIRFLOW__CORE__LOAD_DEFAULT_CONNECTIONS=False.
Run airflow db init.

#### A closer look at the scheduler
Parsing DAG files and storing extracted information in the database
Determining which tasks are ready to execute and placing these in the queued state
Fetching and executing tasks in the queued state

The SchedulerJob has three responsibilities. First, it’s responsible for parsing DAG files and storing extracted information in the database. Let’s inspect what that entails.

##### THE DAG PROCESSOR
The Airflow scheduler periodically processes Python files in the DAGs directory (the directory set by AIRFLOW__CORE__DAGS_FOLDER). This means that even if no change was made to a DAG file,1 it periodically evaluates each DAG file and persists the found DAGs in the Airflow metastore because you can create dynamic DAGs (that change structure based on an external source in Airflow) while the code stays the same. An example is a DAG in which a YAML file is read and tasks are generated based on the content of it. In order to pick up changes in dynamic DAGs, the scheduler reprocesses DAG files periodically.

Processing DAGs takes processing power. The more you re-process your DAG files, the faster changes will be picked up, but at the cost of taking more CPU power. If you know your DAGs do not change dynamically, it’s safe to raise default intervals to alleviate the CPU. The interval of DAG processing is related to four configurations.

|Configuration item|Description|
|---|---|
|AIRFLOW__SCHEDULER__ PROCESSOR_POLL_INTERVAL|The time to wait after completing a scheduler loop. Inside a scheduler loop (among other operations) DAGs are parsed, so the lower this number, the faster DAGs will be parsed.|
|AIRFLOW__SCHEDULER__ MIN_FILE_PROCESS_INTERVAL|The minimum interval for files to be processed (default: 0). Note that there is no guarantee files will be processed at this interval; it’s only a lower boundary, not the actual interval.|
|AIRFLOW__SCHEDULER__ DAG_DIR_LIST_INTERVAL|The minimum time to refresh the list of files in the DAGs folder (default: 300). Already listed files are kept in memory and processed at a different interval. Note that this setting represents a lower boundary; it is not the actual interval.|
|AIRFLOW__SCHEDULER__PARSING_PROCESSES|The maximum number of processes (not threads) to use for parsing all DAG files. Note that this setting represents an upper boundary; it is not the actual number of processes.|

An optimal configuration for your system depends on the number of DAGs, the size of your DAGs (i.e., how long it takes for the DAG processor to evaluate them), and the available resources on the machine on which the scheduler is running. All intervals define a boundary for how often to perform a process; at times the interval value is compared, but it’s possible, for example, that the DAG_DIR_LIST_INTERVAL is checked after 305 seconds while the value is set to 300 seconds.

AIRFLOW__SCHEDULER__DAG_DIR_LIST_INTERVAL is particularly useful to lower. If you find yourself often adding new DAGs and waiting for them to appear, the issue can be addressed by lowering this value.

All DAG processing happens within a while True loop, in which Airflow loops over a series of steps for processing DAG files over and over. In the log files, you will see the output of DAG processing in /logs/dag_processor_manager/dag_processor_manager.log.

Note that these file processing stats are not printed with every iteration but every X number of seconds that AIRFLOW__SCHEDULER__PRINT_STATS_INTERVAL is set to (default: 30 seconds). Also note that the displayed statistics represent the information from the last run, not the results of the last number of PRINT_STATS_INTERVAL seconds.

##### THE TASK SCHEDULER

the scheduler is responsible for determining which task instances may be executed. A while True loop periodically checks for each task instance if a set of conditions are met, such as (among others) if all upstream dependencies are satisfied, if the end of an interval is reached, if the task instance in the previous DAG ran successfully if depends_on_past=True, and so on. Whenever a task instance meets all conditions, it is set to a scheduled state, which means the scheduler decided it met all conditions and is okay to execute.

Another loop in the scheduler determines another set of conditions in which tasks go from a scheduled to queued state. Here, conditions include (among others) if there are enough open slots and if certain tasks have priority over others (given the priority_weight argument). Once all these conditions have been met, the scheduler will push a command to a queue to run the task and set the state of the task instance to queued. This means once the task instance has been placed on a queue, it’s no longer the responsibility of the scheduler. At this point, tasks are now the responsibility of the executor that will read the task instance from the queue and start the task on a worker.

NOTE The task scheduler is responsible for tasks up to the queued state. Once a task is given the queued state, it becomes the responsibility of the executor to run the task.

##### THE TASK EXECUTOR
In general, the task executor process will wait for the task scheduler process to place task instances to execute on a queue. Once placed on this queue, the executor will fetch the task instance from the queue and execute it. Airflow registers each state change in the metastore. The message placed on the queue contains several details of the task instance. In the executor, executing tasks means creating a new process for the task to run in so that it doesn’t bring down Airflow if something fails. In the new process, it executes the CLI command airflow tasks run to run a single task instance, such as the following example (using the LocalExecutor).

```
➥ airflow tasks run [dag_id] [task_id] [execution date] –local –pool [pool id] -sd [dag file path]
 
For example:
➥ airflow tasks run chapter12_task_sla sleeptask 2020-04-04T00:00:00+00:00 
--local --pool default_pool -sd /..../dags/chapter12/task_sla.py
```
Right before executing the command, Airflow registers the state of the task instance as running in the metastore. After this, it executes the task and periodically checks in by sending a heartbeat to the metastore. The heartbeat is yet another while True loop in which Airflow does the following:

Checks if the task has finished.
If finished and the exit code is zero, the task is successful.
If finished and the exit code does not equal zero, the task failed.
If not finished,
* Register the heartbeat and wait X seconds, configured with AIRFLOW__ SCHEDULER__JOB_HEARTBEAT_SEC (default 5).
* Repeat.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-4.png)
 The dotted line represents the full scheduler responsibility. When running the SequentialExecutor/LocalExecutor mode, this is a single process. The CeleryExecutor and KubernetesExecutor run the task executor in separate processes, designed to scale over multiple machines.

### Installing each executor

The executor type is set in Airflow with AIRFLOW__CORE__EXECUTOR, where the value is one of the following:

SequentialExecutor (default)

LocalExecutor

CeleryExecutor

KubernetesExecutor

You can validate the correct installation of any executor by running a DAG. If any task makes it to the running state, it means it went through the cycle of being scheduled, queued, and running, which means it is picked up by the executor.

