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

```
 rank_movies = DockerOperator(
       task_id="rank_movies",
       image="manning-airflow/movielens-ranking",     ❶
       command=[
           "rank-movies",                             ❷
           "--input_path",
           "/data/ratings/{{ds}}.json",
           "--output_path",
           "/data/rankings/{{ds}}.csv",
       ],
       volumes=["/tmp/airflow/data:/data"],
   )
   fetch_ratings >> rank_movies
```
❶ Use the movielens-ranking image.
❷ Call the rank-movies script with the required input/output paths.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-8.png)
Listing 10.16 Log output from the fetch_ratings task
```
[2020-04-13 11:32:56,780] {docker.py:194} INFO - 
➥ Starting docker container from image manning-airflow/movielens-fetch
[2020-04-13 11:32:58,214] {docker.py:244} INFO - 
➥ INFO:root:Fetching ratings from http://movielens:5000 (user: airflow)
 [2020-04-13 11:33:01,977] {docker.py:244} INFO - 
➥ INFO:root:Retrieved 3299 ratings!
 [2020-04-13 11:33:01,979] {docker.py:244} INFO - 
➥ INFO:root:Writing to /data/ratings/2020-04-12.json
```
You can also check the output files from the DAG run by looking at the output files, which (in our example) were written to the /tmp/airflow/data directory on the Docker host.

#### Docker-based workflow
A developer creates Dockerfile(s) for the required image(s), which install the required software and dependencies. The developer (or a CI/CD process) then tells Docker to build the image(s) using the Dockerfile(s).

The Docker daemon builds the corresponding image(s) on the development machine (or a machine in the CI/CD environment).

The Docker daemon pushes the built image(s) to a container registry to expose the image for further use downstream.

A developer creates the DAG using DockerOperators that reference the built image(s).

After the DAG is activated, Airflow starts running the DAG and scheduling DockerOperator tasks for the respective runs.

Airflow workers pick up the DockerOperator task(s) and pull the required image(s) from the container registry.

For each task, the Airflow worker runs a container with the corresponding image and arguments using the Docker daemon installed on the worker.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-9.png)

### Running tasks in Kubernetes
#### Introducing Kubernetes
Kubernetes is essentially organized into two main components: the Kubernetes master (or control plane) and the nodes (figure 10.10). The Kubernetes master is responsible for running many of the different components, including the API server, the scheduler, and other services responsible for managing deployments, storage, and so on. The Kubernetes API server is used by clients such as kubectl (Kubernetes’s main CLI interface) or the Kubernetes Python SDK to query Kubernetes and run commands to initiate deployments. This makes the Kubernetes master the main contact point for managing your containerized applications on a Kubernetes cluster.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-10.png)

#### Setting up Kubernetes
make sure you have access to a Kubernetes cluster and have the kubectl client installed locally. The easiest way to get access is to install one locally (using, for example, Docker for Mac/Windows or Minikube), or to set one up in one of the cloud providers.
```
$ kubectl cluster-info
$ kubectl create namespace airflow
namespace/airflow created
```
Next, we’re going to create some storage resources for our Airflow DAG, which will allow us to store the results of our tasks. These resources are defined as follows using Kubernetes’s YAML syntax for specifying resources.
```
apiVersion: v1
kind: PersistentVolume            ❶
metadata:
 name: data-volume                ❷
 Labels:
   type: local
Spec:
 storageClassName: manual
 capacity:
   storage: 1Gi                   ❸
 accessModes:
   - ReadWriteOnce                ❹
 hostPath:
   path: "/tmp/data"              ❺
---
apiVersion: v1
kind: PersistentVolumeClaim       ❻
metadata:
 name: data-volume                ❼
spec:
 storageClassName: manual
 accessModes:
   - ReadWriteOnce                ❽
 resources:
   requests:
     storage: 1Gi                 ❾
```
❶ Kubernetes specification for defining a persistent volume, a virtual disk that provides space for pods to store data
❷ Name to assign to the volume
❸ Size for the volume
❹ Allow read/write access, one container at a time.
❺ Specify the file path on the host where this storage will be kept.
❻ Kubernetes specification for a persistent volume claim, which represents a reservation of some of the storage in the specified volume
❼ The name of the volume to claim storage space on
❽ Allowed access modes for the storage claim
❾ The amount of storage to claim

In essence, this specification defines two resources used for storage. The first is a Kubernetes volume, and the second is a storage claim, which essentially tells Kubernetes that we need some storage to be used for our containers. This claim can be used by any of the Kubernetes pods run by Airflow to store data (as we’ll see in the next section).

We also need to create a deployment of our MovieLens API, which we will be querying using our DAG. The following YAML allows us to create deployment and service resources for the MovieLens API, which tell Kubernetes how to start running our API service.
```
apiVersion: apps/v1
kind: Deployment                               ❶
metadata:
 name: movielens-deployment                    ❷
 labels:
   app: movielens                              ❸
spec:
 replicas: 1
 selector:
   matchLabels:
     app: movielens
 template:
   metadata:
     Labels:
       app: movielens
   spec:
     containers:                               ❹
     - name: movielens
       image: manning-airflow/movielens-api    ❺
       ports:
       - containerPort: 5000
       env:
       - name: API_USER
         value: airflow
       - name: API_PASSWORD
         value: airflow
---
apiVersion: v1                                 ❻
kind: Service
metadata:
 name: movielens
spec:
 selector:                                     ❼
   app: movielens
 ports:
   - protocol: TCP                             ❽
     port: 80
     targetPort: 5000
```
❶ Kubernetes specification for creating a deployment of a container
❷ Name of the deployment
❸ Labels for the deployment (which are matched in the service)
❹ Specify which containers to include in the deployment, together with their respective ports, environment variables, etc.
❺ Tell Kubernetes to use the latest version of the movielens-api image. (Latest is the default image tag used by Docker/Kubernetes if no specific version tag is specified.)
❻ Kubernetes specification for creating a service, which allows us to connect to a given deployment
❼ Selector that matches the labels of the deployment, linking this service to the deployment
❽ Mapping the service port (80) to the port exposed by the container in the deployment (5000)

#### Using the KubernetesPodOperator
After creating the required Kubernetes resources, we can now start adjusting our Docker-based recommender DAG to use the Kubernetes cluster instead of Docker.

To start running our tasks on Kubernetes, we need to replace our DockerOperators with instances of the KubernetesPodOperator, which are available in the apache-airflow-providers-cncf-kubernetes providers package.12 As the name implies, the KubernetesPodOperator runs tasks within pods on a Kubernetes cluster. The basic API of the operator is as follows.

```
fetch_ratings = KubernetesPodOperator(
       task_id="fetch_ratings",
       image="manning-airflow/movielens-fetch",     ❶
       cmds=["fetch-ratings"],                      ❷
       arguments=[                                  ❸
           "--start_date",
           "{{ds}}",
           "--end_date",
           "{{next_ds}}",
           "--output_path",
           "/data/ratings/{{ds}}.json",
           "--user",
           os.environ["MOVIELENS_USER"],
           "--password",
           os.environ["MOVIELENS_PASSWORD"],
           "--host",
           os.environ["MOVIELENS_HOST"],
       ],
       namespace="airflow",                         ❹
       name="fetch-ratings",                        ❺
       cluster_context="docker-desktop",            ❻
       in_cluster=False,                            ❼
       volumes=[volume],                            ❽
       volume_mounts=[volume_mount],                ❽
       image_pull_policy="Never",                   ❾
       is_delete_operator_pod=True,                 ❿
   )
```
❶ Which image to use
❷ The executable to run inside the container
❸ Arguments to pass to the executable (specified separately here, in contrast to the DockerOperator)
❹ Kubernetes namespace to run the pod in
❺ Name to use for the pod
❻ Name of the cluster to use (in case you have multiple Kubernetes clusters registered)
❼ Specifies that we’re not running Airflow itself inside Kubernetes
❽ Volumes and volume mounts to use in the pod
❾ Specify an image pull policy that requires Airflow to use our locally built images rather than trying to pull images from Docker Hub.
❿ Automatically deletes pods when they finish running

Similar to the DockerOperator, the first few arguments tell the KubernetesPodOperator how to run our task as a container: the image argument tells Kubernetes which Docker image to use, while the cmds and arguments parameters define which executable to run (fetch-ratings) and which arguments to pass to the executable. The remaining arguments tell Kubernetes which cluster to use (cluster_context), in which namespace to run the pod (namespace), and what name to use for the container (name).

We also supply two extra arguments, volumes and volume_mounts, which specify how the volumes we created in the previous section should be mounted into the tasks in the Kubernetes pod. These configuration values are created using two config classes from the Kubernetes Python SDK: V1Volume and V1VolumeMount.
```
from kubernetes.client import models as k8s
 
...
 
volume_claim = k8s.V1PersistentVolumeClaimVolumeSource(    ❶
   claim_name="data-volume"
)
volume = k8s.V1Volume(                                     ❶
   name="data-volume", 
   persistent_volume_claim=volume_claim
)
volume_mount = k8s.V1VolumeMount(
   name="data-volume", 
   mount_path="/data",                                     ❷
   sub_path=None, 
   read_only=False,                                        ❸
)
```
❶ References to the previously created storage volume and claim
❷ Where to mount the volume
❸ Mount the volume as writable.

```
import datetime as dt
import os
 
from kubernetes.client import models as k8s
 
from airflow import DAG
from airflow.providers.cncf.kubernetes.operators.kubernetes_pod import (
   KubernetesPodOperator,
)
 
with DAG(
   dag_id="02_kubernetes",
   description="Fetches ratings from the Movielens API using kubernetes.",
   start_date=dt.datetime(2019, 1, 1),
   end_date=dt.datetime(2019, 1, 3),
   schedule_interval="@daily",
) as dag:
   volume_claim = k8s.V1PersistentVolumeClaimVolumeSource(...)
   volume = k8s.V1Volume(...)
   volume_mount = k8s.V1VolumeMount(...)
 
   fetch_ratings = KubernetesPodOperator(
       task_id="fetch_ratings",
       image="manning-airflow/movielens-fetch",     ❶
       cmds=["fetch-ratings"],                      ❷
       arguments=[                                  ❸
           "--start_date",
           "{{ds}}",
           "--end_date",
           "{{next_ds}}",
           "--output_path",
           "/data/ratings/{{ds}}.json",
           "--user",
           os.environ["MOVIELENS_USER"],
           "--password",
           os.environ["MOVIELENS_PASSWORD"],
           "--host",
           os.environ["MOVIELENS_HOST"],
       ],
       namespace="airflow",                         ❹
       name="fetch-ratings",                        ❺
       cluster_context="docker-desktop",            ❻
       in_cluster=False,                            ❼
       volumes=[volume],                            ❽
       volume_mounts=[volume_mount],                ❽
       image_pull_policy="Never",                   ❾
       is_delete_operator_pod=True,                 ❿
   )
   rank_movies = KubernetesPodOperator(
       task_id="rank_movies",
       image="manning-airflow/movielens-rank",
       cmds=["rank-movies"],
       arguments=[
           "--input_path",
           "/data/ratings/{{ds}}.json",
           "--output_path",
           "/data/rankings/{{ds}}.csv",
       ],
       namespace="airflow",
       name="fetch-ratings",
       cluster_context="docker-desktop",
       in_cluster=False,
       volumes=[volume],
       volume_mounts=[volume_mount],
       image_pull_policy="Never",
       is_delete_operator_pod=True,
   )
 
   fetch_ratings >> rank_movies
```
After finishing the DAG, we can start running it by enabling it from the Airflow web UI. After waiting a few moments, we should see Airflow starting to schedule and run our tasks (figure 10.11). For more detail, you can open the log of an individual task instance by clicking on the task and then clicking View logs. This shows you the output of the task, which should look something like this.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-11.png)

#### Differences with Docker-based workflows
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781617296901/files/OEBPS/Images/10-12.png)
One is that the task containers are no longer executed on the Airflow worker node but on a separate (Kubernetes) node within the Kubernetes cluster. This means that any resources used on the worker are fairly minimal, and you can use functionality in Kubernetes to make sure your task is deployed to a node with the correct resources (e.g., CPU, memory, GPU).

Second, any storage will no longer be accessed from the Airflow worker but needs to be made available to the Kubernetes pod. Typically this means using storage provided via Kubernetes (as we have shown with Kubernetes volumes and storage claims); however, you can also use different types of network/cloud storage, as long as the pod has the appropriate access to the storage.

Overall, Kubernetes provides considerable advantages over Docker, especially w.r.t. scalability, flexibility (e.g., providing different resources/nodes for different workloads), and managing other resources such as storage, secrets, and so on. Additionally, Airflow itself can be run on top of Kubernetes, meaning that you can have your entire Airflow setup running on a single, scalable, container-based infrastructure.t