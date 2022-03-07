Identifying some challenges involved in managing Airflow deployments
Examining how containerized approaches can help simplify Airflow deployments
Running containerized tasks in Airflow on Docker
Establishing a high-level overview of workflows in developing containerized DAGs

### Challenges of many different operators
Operators are arguably one of the strong features of Airflow, as they provide great flexibility to coordinate jobs across many different types of systems.
However, creating and managing DAGs with many different operators can be quite challenging due to the complexity involved.

Note that this relatively simple DAG already uses three different operators: an HttpOperator (or some other API operator) for accessing the API, a PythonOperator for executing the Python recommender function, and a MySQLOperator for storing the results.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-1.png)

#### Operator interfaces and implementations
A drawback of using different operators for each of these tasks is that we need to familiarize ourselves with the interfaces and inner workings of each operator to use them effectively. Additionally, if we were to encounter bugs in any of the operators1 we would need to spend valuable time and resources on tracking down the underlying issues and fixing them. 

#### Complex and conflicting dependencies
Another challenge in using many different operators is that each generally requires its own set of dependencies (Python or otherwise)

Because of the way that Airflow is set up, all of these dependencies need to be installed in the environment that runs the Airflow scheduler, as well as the Airflow workers themselves. When using many different operators, this requires many dependencies to be installed,2 leading to potential conflicts (figure 10.2) and a great deal of complexity in setting up and maintaining these environments (not to mention the potential security risks with installing so many different software packages). Conflicts are particularly a problem in Python environments, as Python does not provide any mechanism for installing multiple versions of the same package in the same environment.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-2.png)

#### Moving toward a generic operator

### containers
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-3.png)

### Containers and Airflow
you can use container-based operators (such as the DockerOperator and the KubernetesPodOperators) to define tasks.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-5.png)
#### Why use containers?
One of the biggest advantages of using (Docker) containers is that they provide an easier approach for managing dependencies. By creating different images for different tasks, you can install the exact dependencies required by each of the tasks into their respective image. As tasks then run in isolation within these images, you no longer have to deal with conflicts in dependencies between tasks (figure 10.6). As an additional advantage, you don’t have to install any task dependencies in the Airflow worker environment (only in Docker), as the tasks are no longer run directly on the workers.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-6.png)

#### Running tasks in Docker
The easiest way to run a task in a container with Airflow is to use the DockerOperator, which is available in the apache-airflow-providers-docker4 provider package. As the name of the operator insinuates, the DockerOperator allows you to run tasks in containers using Docker.
```
rank_movies = DockerOperator(
       task_id="rank_movies",
       image="manning-airflow/movielens-ranking",    ❶
       command=[                                     ❷
           "rank_movies.py",
           "--input_path",
           "/data/ratings/{{ds}}.json",
           "--output_path",
           "/data/rankings/{{ds}}.csv",
       ],
        volumes=["/tmp/airflow/data:/data"],          ❸
```
❶ Tell the DockerOperator which image to use.
❷ Specify which command to run in the container.
❸ Define which volumes to mount inside the container (format: host_path: container_path).

Note that we also provide an extra volumes argument that mounts a data directory into the container so that we can provide input data to the container and also keep the results after the task/container finishes.

First, Airflow tells a worker to execute the task by scheduling it (1). Next, the DockerOperator executes a docker run command on the Worker machine with the appropriate arguments (2). Then, if needed, the Docker daemon fetches the required Docker image from the registry (3). Finally, Docker creates a container running the image (4) and mounts the local volume into the container (5). As soon as the command finishes, the container is terminated and the DockerOperator retrieves the results in the Airflow worker.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-7.png)

#### Creating container images for tasks
To be able to run this process within a container, we first need to convert the code we wrote for fetching ratings in chapter 8 into a script that can be easily run inside the container.
```
```