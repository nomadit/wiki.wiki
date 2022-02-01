In Helm 2, instance names were cluster-wide. You could only have an instance named mysite once per cluster. In Helm 3, naming has been changed. Now instance names are scoped to Kubernetes namespaces. We could install two instances named mysite as long as they each lived in a different namespace.

For example, the following is perfectly legal in Helm 3, though it would have generated a fatal error in Helm 2:
```
$ kubectl create ns first
$ kubectl create ns second
$ helm install --namespace first mysite bitnami/drupal
$ helm install --namespace second mysite bitnami/drupal
```
The Helm core maintainers consider it a good practice to keep your configuration values in a YAML file. It is important to keep in mind, though, that if a configuration file has sensitive information (like a password or authentication token), you should take steps to ensure that this information is not leaked.

You can specify the --values flag multiple times. Some people use this feature to have “common” overrides in one file and specific overrides in another.
```
drupalUsername: admin
drupalEmail: admin@example.com
mariadb:
  db:
    name: "my-database"
```
You will need to use a dotted notation: --set mariadb.db.name=my-database. This can get verbose when setting multiple values.

Helm can install many things into the same cluster—even multiple instances of the same chart.
we installed a Drupal instance into the namespace first. We can see that with helm list --namespace first.
```
$ helm list --all-namespaces
NAME    NAMESPACE  REVISION  UPDATED        STATUS     CHART         APP VERSION
mysite  default    1         2020-06-14...  deployed   drupal-7.0.0  9.0.0
mysite  first      1         2020-06-14...  deployed   drupal-7.0.0  9.0.0
mysite  second     1         2020-06-14...  deployed   drupal-7.0.0  9.0.0
```
When you run helm install, it creates the installation. To modify that installation, use helm upgrade.
This is an important distinction to make in the present context because upgrading an installation can consist of two different kinds of changes:

You can upgrade the version of the chart
You can upgrade the configuration of the installation

a release is a particular combination of configuration and chart version for an installation.
Note that we are using the --set flag to keep examples compact, but would recommend using a values.yaml file in regular scenarios:
```
$ helm install mysite bitnami/drupal --set ingress.enabled=false
```
With ingress turned off, we can work on getting our site all set up to our liking. Then when we are ready, we can create a new release that enables the ingress feature:
```
$ helm upgrade mysite bitnami/drupal --set ingress.enabled=true
```
In this case, we are running an upgrade that will only change the configuration.
The preceding example will only change the ingress configuration. Nothing changes with the database, or even with the web server running Drupal. For that reason, nothing will be restarted or deleted and re-created. This can occasionally confuse new Helm users, but it is by design. The Kubernetes philosophy is to make changes in the most streamlined way possible, and Helm seeks to follow this philosophy.

On occasion, you may want to force one of your services to restart. This is not something you need to use Helm for. You can simply use kubectl itself to restart things. With an operating system’s package manager, you do not use the package manager to restart a program. Likewise, you don’t need to use Helm to restart your web server or database.

As you can see, the default policy of Helm is to attempt to use the latest version of a chart. If you would prefer to stay on a particular version of a chart, you can explicitly declare this:
```
$ helm upgrade mysite bitnami/drupal --version 6.2.22
```
While we strongly advise using the pattern discussed here, and specifying --values each time, there is an upgrade shortcut available that will just reuse the last set of values that you sent:

```
$ helm upgrade mysite bitnami/drupal --reuse-values
```
The --reuse-values flag will tell Helm to reload the server-side copy of the last set of values, and then use those to generate the upgrade. This method is okay if you are always just reusing the same values. However, the Helm maintainers strongly suggest not trying to mix --reuse-values with additional --set or --values options. Doing so can make troubleshooting complicated and can quickly lead to unmaintainable installations in which nobody is sure how certain configuration parameters were set. While Helm does retain some state information, it is not a configuration management tool. Users are advised to manage configuration using their own tools and explicitly pass that configuration to Helm in each invocation.

To remove a Helm installation, use the helm uninstall command:

```
$ helm uninstall mysite
```
Note that this command does not need a chart name (bitnami/drupal) or any configuration files. It simply needs the name of the installation.
Like install, list, and upgrade, you can supply a --namespace flag to specify that you want to delete an installation from a specific namespace:

```
$ helm uninstall mysite --namespace first
```
