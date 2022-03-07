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
...
from pathlib import Path
 
@click.command()
@click.option(...)                                                    ❶
...
def main(start_date, end_date, output_path, 
         host, user, password, batch_size):
   """CLI script for fetching ratings from the movielens API."""
 
   session = requests.Session()                                       ❷
   session.auth = (user, password)
 
   logging.info("Fetching ratings from %s (user: %s)", host, user)    ❸
   ratings = list(
       _get_ratings(                                                  ❹
           session=session,
           host=host,
           start_date=start_date,
           end_date=end_date,
           batch_size=batch_size,
       )
   )
   logging.info("Retrieved %d ratings!", len(ratings))
   output_path = Path(output_path)
   output_dir = output_path.parent                                    ❺
   output_dir.mkdir(parents=True, exist_ok=True)
   logging.info("Writing to %s", output_path)
   with output_path.open("w") as file_:                               ❻
       json.dump(ratings, file_)

```
❶ Define the different CLI arguments for click. Omitted here for brevity; full implementation is available in the code samples.
❷ Sets up the requests session for performing HTTP requests, with the correct authentication details
❸ Logging is used to provide feedback to the user.
❹ Uses our _get_ratings function (omitted for brevity) for fetching ratings using the provided session
❺ Makes sure the output directory exists
❻ Writes the output as JSON to the output directory

```
FROM python:3.8-slim
RUN pip install click==7.1.1 requests==2.23.0                  ❶
COPY scripts/fetch_ratings.py /usr/bin/local/fetch-ratings     ❷
RUN chmod +x /usr/bin/local/fetch-ratings
ENV PATH="/usr/local/bin:${PATH}"                              ❸
```
❶ Install the required dependencies.
❷ Copy the fetch_ratings script and make it executable.
❸ Ensure the script is on the PATH (so it can be run without having to specify the full path to the script).

```
COPY requirements.txt /tmp/requirements.txt
RUN pip install -r /tmp/requirements.txt
```
```
$ docker build -t manning-airflow/movielens-fetch .
$ docker run --rm manning-airflow/movielens-fetch fetch-ratings --help
Usage: fetch-ratings [OPTIONS]
 
  CLI script for fetching movie ratings from the movielens API.
 
Options:
  --start_date [%Y-%m-%d]  Start date for ratings.  [required]
  --end_date [%Y-%m-%d]    End date for ratings.  [required]
  --output_path FILE       Output file path.  [required]
  --host TEXT              Movielens API URL.
  --user TEXT              Movielens API user.  [required]
  --password TEXT          Movielens API password.  [required]
  --batch_size INTEGER     Batch size for retrieving records.
  --help                   Show this message and exit.
```
#### Building a DAG with Docker tasks
```
import datetime as dt
 
from airflow import DAG
from airflow.providers.docker.operators.docker import DockerOperator
 
with DAG(
   dag_id="01_docker",
   description="Fetches ratings from the Movielens API using Docker.",
   start_date=dt.datetime(2019, 1, 1),
   end_date=dt.datetime(2019, 1, 3),
   schedule_interval="@daily",
) as dag:
   Fetch
ratings = DockerOperator(
       task_id="fetch_ratings",
       image="manning-airflow/movielens-fetch",    ❶
       command=[
           "fetch-ratings",                        ❷
           "--start_date",
           "{{ds}}",
           "--end_date",
           "{{next_ds}}",
           "--output_path",
           "/data/ratings/{{ds}}.json",
           "--user",
           os.environ["MOVIELENS_USER"],           ❸
           "--password",
           os.environ["MOVIELENS_PASSWORD"],
           "--host",
           os.environ["MOVIELENS_HOST"],
       ], 
       volumes=["/tmp/airflow/data:/data"],        ❹
       network_mode="airflow",                     ❺
)
```
❶ Tell the DockerOperator to use the movielens-fetch image.
❷ Run the fetch-ratings script in the container with the required arguments.
❸ Provide host and authentication details for our API.
❹ Mount a volume to store data. Note that this host path is on the Docker host, not the Airflow container.
❺ Make sure the container is attached to the airflow Docker network so that it can reach the API (which is running on the same network).

