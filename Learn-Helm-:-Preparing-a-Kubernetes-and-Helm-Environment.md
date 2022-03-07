Use the following command for Windows:
> choco install minikube

Use the following command for macOS:
$ brew install minikube

https://github.com/kubernetes/minikube/releases/:

In order to execute minikube, Linux and macOS users may need to add the executable bit by running the chmod command:
$ chmod u+x

You can then move the minikube binary to a new location by using the mv command. The following example moves minikube to a common PATH location on Linux:
$ mv minikube /usr/local/bin/

You can verify your Minikube installation by running minikube version and ensuring that the displayed version corresponds with the version that was downloaded:
$ minikube version

minikube version: v1.5.2

commit: 792dbf92a1de583fcee76f8791cff12e0c9440ad-dirty

Installing VirtualBox
Use the following code to install VirtualBox on Windows:
> choco install virtualbox

Use the following code to install VirtualBox on macOS:
$ brew cask install virtualbox

Use the following code to install VirtualBox on Debian-based Linux:
$ apt-get install virtualbox

Use the following code to install VirtualBox on RHEL-based Linux:
$ dnf install VirtualBox

Configuring VirtualBox as the designated hypervisor
VirtualBox can be made the default hypervisor by setting the vm-driver option of minikube to virtualbox:

$ minikube config set vm-driver virtualbox

Note that this command may produce the following warning:

These changes will take effect upon a minikube delete and then a minikube start

This message can be safely ignored if there are no active Minikube clusters on the workstation. This command states that any existing Kubernetes clusters will not make use of VirtualBox as the hypervisor until the cluster is deleted and then recreated.

The change to VirtualBox can be confirmed by assessing the value of the vm-driver configuration option:

$ minikube config get vm-driver

If all is well, the output will be as follows:

Virtualbox

By default, Minikube will allocate two CPUs and 2 GB of RAM to its VM.

Run the following command to increase the default memory allocation of new Minikube VMs to 4 GB (4000 MB).
$ minikube config set memory 4000

This change can be verified by running the minikube config get memory command, similar to the way the vm-driver change was verified previously.

Minikube has three key subcommands:

start
stop
delete

The start subcommand is used to create a single-node Kubernetes cluster. It will create a VM and bootstrap the cluster within it. The command will terminate once the cluster is ready:

$ minikube start

minikube v1.5.2 on Fedora 30

  Creating virtualbox VM (CPUs=2, Memory=4000MB, Disk=20000MB) ...

  Preparing Kubernetes v1.16.2 on Docker '18.09.9' ...

  Pulling images ...

  Launching Kubernetes ...

  Waiting for: apiserver

  Done! kubectl is now configured to use 'minikube'

The stop subcommand is used to shut down the cluster and the VM. The state of the cluster and VM are saved to the disk, allowing users to run the start subcommand again to quickly begin working, rather than having to build a new VM from scratch. You should try to get into the habit of running minikube stop when you have finished working with a cluster that you would like to return to later:

$ minikube stop

  Stopping 'minikube' in virtualbox ...

  'minikube' stopped.

The delete subcommand is used to delete a cluster and the VM. This command erases the state of the cluster and VM, freeing up the space on the disk that was previously allocated. The next time minikube start is executed, a fresh cluster and VM will be created. You should run the delete subcommand when you would like to remove all of the allocated resources and work on a fresh Kubernetes cluster on your next invocation of minikube start:

$ minikube delete

  Deleting 'minikube' in virtualbox ...

  The 'minikube' cluster has been deleted.

  Successfully deleted profile 'minikube'

$ minikube kubectl version

  Downloading kubectl v1.16.2

This command will install kubectl to the $HOME/.kube/cache/v1.16.2 directory. 

$ minikube kubectl -- version –client

Client Version: version.Info{Major:'1', Minor:'16', GitVersion:'v1.16.2', GitCommit:'c97fe5036ef3df2967d086711e6c0c405941e14b', GitTreeState:'clean', BuildDate:'2019-10-15T19:18:23Z', GoVersion:'go1.12.10', Compiler:'gc', Platform:'linux/amd64'}

it can be achieved on a Linux machine:

$ sudo cp ~/.kube/cache/v1.16.2/kubectl /usr/local/bin/

Once complete, kubectl can be invoked as a standalone binary, as illustrated:

$ kubectl version –client

Client Version: version.Info{Major:'1', Minor:'16', GitVersion:'v1.16.2', GitCommit:'c97fe5036ef3df2967d086711e6c0c405941e14b', GitTreeState:'clean', BuildDate:'2019-10-15T19:18:23Z', GoVersion:'go1.12.10', Compiler:'gc', Platform:'linux/amd64'}

One way that kubectl can be installed without Minikube is with native package management. The following list demonstrates how this can be done on different operating systems:

Use the following command to install kubectl on Windows:
> choco install kubernetes-cli

Use the following command to install kubectl on macOS:
$ brew install kubernetes-cli

Use the following command to install kubectl on Debian-based Linux:
$ sudo apt-get update && sudo apt-get install -y apt-transport-https gnupg2

$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

$ echo 'deb https://apt.kubernetes.io/ kubernetes-xenial main' | sudo tee -a /etc/apt/sources.list.d/kubernetes.list

$ sudo apt-get update

$ sudo apt-get install -y kubectl

Use the following command to install kubectl RPM-based Linux:
$ cat <<EOF > /etc/yum.repos.d/kubernetes.repo

[kubernetes]

name=Kubernetes

baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64

enabled=1

gpgcheck=1

repo_gpgcheck=1

gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg

EOF

$ yum install -y kubectl

Helm provides the repo subcommand to allow users to manage configured chart repositories.

Here are the five repo subcommands:

add: To add a chart repository
list: To list chart repositories
remove: To remove a chart repository
update: To update information on available charts locally from chart repositories
index: To generate an index file given a directory containing packaged charts

$ helm repo add $REPO_NAME $REPO_URL

 As a result, Helm is not automatically aware when a chart is updated. You can instruct Helm to check for updates from each added repository by running the repo update subcommand. Once this command is executed, you will be able to install the latest charts from each repository:

$ helm repo update

Hang tight while we grab the latest from your chart repositories...

...Successfully got an update from the 'bitnami' chart repository

Update Complete. Happy Helming!

You may also need to remove repositories that have been added previously. This can be accomplished by using the repo remove subcommand:

$ helm repo remove bitnami

'bitnami' has been removed from your repositories

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9781839214295/files/image/011.jpg)
helm diff: Performs a diff between a deployed release and a proposed Helm upgrade
helm secrets: Used to help conceal secrets from Helm charts
helm monitor: Used to monitor a release and perform a rollback if certain events occur
helm unittest: Used to perform unit testing on a Helm chart

Environment variables
Helm relies on the existence of externalized variables to configure low-level options. The Helm documentation lists six primary environment variables used to configure Helm:

XDG_CACHE_HOME: Sets an alternative location for storing cached files
XDG_CONFIG_HOME: Sets an alternative location for storing Helm configuration
XDG_DATA_HOME: Sets an alternative location for storing Helm data
HELM_DRIVER: Sets the backend storage driver
HELM_NO_PLUGINS: Disables plugins
KUBECONFIG: Sets an alternative Kubernetes configuration file

