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

#### Setting up the SequentialExecutor
The default executor in Airflow is the SequentialExecutor (figure 12.5). The task executor part of the scheduler is run in a single subprocess, within which tasks are run one by one, so it’s the slowest method of task execution. However, it is convenient for testing because it requires no configuration.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-5.png)
The SequentialExecutor works with a SQLite database. Running airflow db init without any configuration will initialize a SQLite database in your $AIRFLOW_HOME directory, which is a single file named airflow.db. After that, start two processes:

airflow scheduler
airflow webserver

#### Setting up the LocalExecutor
Setting up Airflow with the LocalExecutor is not much different from the SequentialExecutor setup (figure 12.6). Its architecture is similar to the SequentialExecutor but with multiple subprocesses, so tasks can be executed in parallel, and thus it performs faster. Each subprocess executes one task, and subprocesses can run in parallel.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-6.png)
With the LocalExecutor all components can run on a separate machine. However, subprocesses created by the scheduler all run on one single machine.
Also, the SequentialExecutor is coupled to a SQLite database, while all other executors can work with more sophisticated databases such as MySQL and PostgreSQL, resulting in better performance.

To configure the LocalExecutor, set AIRFLOW__CORE__EXECUTOR to LocalExecutor. The scheduler can spawn a maximum number of subprocesses configured by AIRFLOW __CORE__PARALLELISM (default 32). Technically, these are not new processes but rather processes forked from the parent (scheduler) process.

There are other ways to limit the number of parallel tasks (e.g., by lowering the default pool size, AIRFLOW__CORE__DAG_CONCURRENCY, or AIRFLOW__CORE__MAX_ACTIVE _RUNS_PER_DAG).

Database-wise, install Airflow with the extra dependencies for the corresponding database system:

MySQL: pip install apache-airflow[mysql]
PostgreSQL: pip install apache-airflow[postgres]

The LocalExecutor is easy to set up and can get you decent performance. The system is limited by the resources of the scheduler’s machine. Once the LocalExecutor no longer suffices (e.g., in terms of performance or redundancy), the CeleryExecutor and KubernetesExecutor, which we address in sections 12.2.3 and 12.2.4, respectively, are the logical next steps.

#### Setting up the CeleryExecutor
The CeleryExecutor is built on top of the Celery project. Celery provides a framework for distributing messages to workers via a queuing system

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-7.png)
both the scheduler and Celery workers require access to both the DAGs and the database. For the database, this is not a problem since you can connect to it with a client. For the DAGs folder, this can be challenging to set up. You make the DAGs available to all machines either via a shared file system or by building a containerized setup where the DAGs are built into an image with Airflow. In the containerized setup, any change to the DAG code will result in a redeployment of the software.

To get started with Celery, first install Airflow with the Celery extra dependencies and configure the executor:

pip install apache-airflow[celery]
AIRFLOW__CORE__EXECUTOR=CeleryExecutor

The queueing system can be anything that Celery supports, which is Redis, RabbitMQ , and AWS SQS at the time of writing. In Celery, the queue is called broker. Installing a broker is not in the scope of this book, but after installation you must configure Airflow to the broker by setting AIRFLOW__CELERY__BROKER_URL:

Redis: AIRFLOW__CELERY__BROKER_URL=redis://localhost:6379/0
RabbitMQ: AIRFLOW__CELERY__BROKER_URL=amqp://user:pass@localhost:5672//

Check the documentation for your queueing system for the corresponding URI format. The BROKER_URL allows the scheduler to send messages to the queue. For the Celery workers to communicate with the Airflow metastore, we must also configure AIRFLOW__CELERY__RESULT_BACKEND. In Celery the prefix db+ is used to indicate a database connection:

MySQL: AIRFLOW__CELERY__RESULT_BACKEND=db+mysql://user:pass@localhost/airflow
PostgreSQL: AIRFLOW__CELERY__RESULT_BACKEND=db+postgresql://user:pass@ localhost/airflow

Ensure the DAGs folder is also accessible on the worker machines on the same path, as configured by AIRFLOW__CORE__DAGS_FOLDER. After this, we should be good to go:

Start Airflow webserver.
Start Airflow scheduler.
Start Airflow Celery worker.

To monitor the status of the system, we can set up Flower, a web-based monitoring tool for Celery in which we can inspect (among others) workers, tasks, and the status of the whole Celery system. The Airflow CLI also provides a convenience command to start Flower: airflow celery flower. By default, Flower runs on port 5555. After starting, browse to http:/ /localhost:5555 (figure 12.8).

#### Setting up the KubernetesExecutor
 Set AIRFLOW__CORE__EXECUTOR= KubernetesExecutor to use it. As the name implies, this executor type is coupled to Kubernetes, which is the most used system for running and managing software in containers. Many companies run their software on Kubernetes, since containers provide an isolated environment that ensures what you develop on your computer runs the same on the production system. Thus, the Airflow community expressed a strong desire to run Airflow on Kubernetes. 

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-10.png)
 all tasks run in a pod in Kubernetes. While it is not necessary to run the webserver, scheduler, and database in Kubernetes, it is sensible to also run it there when using the KubernetesExecutor.

A pod is created every time a task is executed. When the scheduler decides to run a task, it sends a pod creation request to the Kubernetes API, which then creates a pod running an Airflow container, with the command airflow tasks run ...
Kubernetes itself monitors the status of the pod.

At the time of writing, an official Airflow Helm chart is available on the master branch of the Airflow project. However, it is not yet available on public Helm repositories at the time of writing. The minimal installation instructions are therefore (assuming a functioning Kubernetes cluster and Helm 3+) as follows.
```
$ curl -OL https://github.com/apache/airflow/archive/master.zip      ❶
$ unzip master.zip
$ kubectl create namespace airflow                                   ❷
$ helm dep update ./airflow-master/chart                             ❸
$ helm install airflow ./airflow-master/chart --namespace airflow    ❹
 
NAME: airflow
LAST DEPLOYED: Wed Jul 22 20:40:44 2020
NAMESPACE: airflow
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
Thank you for installing Airflow!
 
Your release is named airflow.
 
➥ You can now access your dashboard(s) by executing the following
command(s) and visiting the corresponding port at localhost in your browser:
 
Airflow dashboard:
➥ kubectl port-forward svc/airflow-webserver 8080:8080 --namespace airflow
```
❶ Download the Airflow source code containing the Helm chart.
❷ Create an Airflow namespace in Kubernetes.
❸ Download specified versions of dependent Helm charts.
❹ Install the Airflow Helm chart.

One of the trickier parts of setting up the KubernetesExecutor is determining how to distribute DAG files between Airflow processes. There are three methods for this:

Share DAGs between pods with a PersistentVolume.
Pull the latest DAG code from a repository with a Git-sync init container.
Build the DAGs into the Docker image.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-11.png)
 Without containers, a developer pushes code to a repository, after which the code should be made available to both Airflow processes.

In more practical words, say you have a shared file system such as NFS (network file system) to share files between the Airflow scheduler and worker machines. You develop code on your development machine but cannot copy files directly to the NFS file system because it does not have an interface to the internet. To copy your files onto the NFS, it must be mounted to a machine, and files must be written onto it via an application running on the same machine, such as FTP 

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-12.png)
Files cannot be written directly to NFS because it provides no internet interface. For sending and receiving files over the internet, we could use FTP to store files on the same machine as the NFS is mounted to.
a developer or CI/CD system can push Airflow code to the Airflow system via an FTP server, which runs on one of the Airflow machines. Via the FTP server, the NFS volume should be made accessible for the CI/CD system to push DAG files to and make it accessible to all Airflow machines.

This is a common challenge for various reasons, such as security or network limitations. In that case, an often seen solution is to pull the code in from an Airflow machine, via a DAG named “the DAG puller DAG.”
```
import datetime
 
from airflow.models import DAG
from airflow.operators.bash import BashOperator
 
dag = DAG(
   dag_id="dag_puller",
   default_args={"depends_on_past": False},           ❶
   start_date=datetime.datetime(2020, 1, 1),
   schedule_interval=datetime.timedelta(minutes=5),   ❷
   catchup=False,                                     ❶
)
 
fetch_code = BashOperator(
   task_id="fetch_code",
   bash_command=(
       "cd /airflow/dags && "
       "git reset --hard origin/master"               ❸
   ),
   dag=dag,
)
```
❶ Ignore all dependencies; always run tasks.
❷ Pull the latest code every five minutes.
❸ Requires Git to be installed and configured

With the DAG puller DAG, the latest code from the master branch is pulled onto the Airflow machine every five minutes (figure 12.13). This obviously imposes a delay between the code on the master branch and the deployment of the code in Airflow, but it’s sometimes the most practical solution.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-13.png)

SHARE DAGS BETWEEN PODS WITH A PERSISTENTVOLUME

PersistentVolumes are Kubernetes’s abstraction over storage and allow mounting shared volumes to containers without having to know the underlying storage technology, such as NFS, Azure File Storage, or AWS EBS. One of the trickier parts is to set up a CI/CD pipeline where DAG code is pushed to the shared volume, which typically does not provide out-of-the-box functionality for pushing directly to the shared volume. To enable sharing DAGs with a PersistentVolume, set the configuration item AIRFLOW__KUBERNETES__DAGS_VOLUME_CLAIM to the name of the volume (“VolumeClaim” in Kubernetes) on the Airflow pod. DAG code must be copied to the volume, either with a pushing method, as shown in figure 12.12, or a pulling method, as shown in listing 12.5. The solution might depend on your chosen volume type, so refer to the Kubernetes documentation on volumes for more information.

PULL THE LATEST DAG CODE FROM A REPOSITORY WITH A GIT-SYNC INIT CONTAINER

The Airflow configuration holds a list of settings for pulling a Git repository via a sidecar container before running an Airflow task (not complete):

AIRFLOW__KUBERNETES__GIT_REPO = https://mycompany.com/repository/airflow
AIRFLOW__KUBERNETES__GIT_BRANCH = master
AIRFLOW__KUBERNETES__GIT_SUBPATH = dags
AIRFLOW__KUBERNETES__GIT_USER = username
AIRFLOW__KUBERNETES__GIT_PASSWORD = password
AIRFLOW__KUBERNETES__GIT_SSH_KEY_SECRET_NAME = airflow-secrets
AIRFLOW__KUBERNETES__GIT_DAGS_FOLDER_MOUNT_POINT = /opt/airflow/dags
AIRFLOW__KUBERNETES__GIT_SYNC_CONTAINER_REPOSITORY = k8s.gcr.io/git-sync
AIRFLOW__KUBERNETES__GIT_SYNC_CONTAINER_TAG = v3.1.2
AIRFLOW__KUBERNETES__GIT_SYNC_INIT_CONTAINER_NAME = git-sync-clone

While not all details are necessary to fill, setting the GIT_REPO and credentials (USER + PASSWORD, or GIT_SSH_KEY_SECRET_NAME) will enable the Git sync. Airflow will create a sync container that pulls the code from the configured repository before starting a task.

BUILD THE DAGS INTO THE DOCKER IMAGE

Lastly, building the DAG files into the Airflow image is also a popular option for its immutability; any change to DAG files results in the build and deployment of a new Docker image so that you are always certain which version of your code you are running on. To tell the KubernetesExecutor you’ve built DAG files into the image, set AIRFLOW__KUBERNETES__DAGS_IN_IMAGE=True.

The build and deployment process becomes a little different (figure 12.14).

Building an Airflow image together with DAG code provides several benefits:

We are certain which version of the code is currently deployed.
We can run the same Airflow environment locally as on production.
Conflicts between new dependencies are found at build time, not at run time.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/12-14.png)

If we zoom in on the build, for performance it’s preferable to install Airflow and add your DAG code in two separate steps:

Installation dependencies.
Add only DAG code.

The reason for this split is that Airflow contains lots of dependencies, which can take in the order of minutes to build. You probably will not change dependencies often during development but will mostly change DAG code. To avoid reinstalling dependencies with every small change, copy your DAG code into the image in a separate step. If your CI/CD system caches Docker layers, this could be in a separate Docker statement, because you can retrieve the base layers quickly. If your CI/CD system does not cache Docker layers, it’s wise to build one base image for Airflow and dependencies and a second image for adding only the DAG code. Let’s illustrate how the latter option works with two Dockerfiles.2 First is the base Dockerfile.

```
FROM apache/airflow:2.0.0-python3.8     ❶
 
USER root                               ❷
 
RUN apt-get update && \
    apt-get install -y gcc && \
    apt-get autoremove -y && \
    apt-get clean -y && \
    rm -rf /var/lib/apt/lists/*
 
USER airflow                            ❸
COPY requirements.txt /opt/airflow/requirements.txt
RUN pip install --user -r /opt/airflow/requirements.txt && \
    rm /opt/airflow/requirements.txt
```
❶ Base on the official Airflow image
❷ Default user is a non-root user Airflow, so switch to root for installation.
❸ Switch back to Airflow after installation.

