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
In Helm 2, history was retained by default. In Helm 3, the default was changed to deleting history. Different organizations prefer different policies, but core maintainers found that when most people uninstalled, they expected all traces of the installation to be destroyed.

1. Load the entire chart, including its dependencies.
2. Parse the values.
3. Execute the templates, generating YAML.
4. Parse the YAML into Kubernetes objects to verify the data.
5. Send it to Kubernetes.

```
$ helm install mysite bitnami/drupal --set drupalUsername=admin
```
it will transform --set drupalUsername=admin into a value that can be injected into the templates. This value will be combined with the default values in the chart’s values.yaml file. Helm does some basic checks against the data. If it has trouble parsing the user input, or if the default values are corrupt, it will exit with an error. Otherwise, it will build a single big values object that the template engine can use for substitutions.

It is important to note that, when executed, some Helm templates require information about Kubernetes. So during template rendering, Helm may contact the Kubernetes API server. This is an important topic that we will discuss in a moment.

The output of the preceding step is then parsed from YAML into Kubernetes objects. Helm will perform some schema-level validation at this point, making sure that the objects are well-formed. Then they will be serialized into the final YAML format for Kubernetes.

In the last phase, Helm sends the YAML data to the Kubernetes API server. This is the server that kubectl and other Kubernetes tools interact with.

The API server will run a series of checks on the submitted YAML. If Kubernetes accepts the YAML data, Helm will consider the deployment a success. But if Kubernetes rejects the YAML, Helm will exit with an error.

### The --dry-run Flag

When you supply this flag, it will cause Helm to step through the first four phases (load the chart, determine the values, render the templates, format to YAML). But when the fourth phase is finished, Helm will dump a trove of information to standard output, including all of the rendered templates. Then it will exit without sending the objects to Kubernetes and without creating any release records.

This dry-run feature provides Helm users a way to debug the output of a chart before it is sent on to Kubernetes. With all of the templates rendered, you can inspect exactly what would have been submitted to your cluster. And with the release data, you can verify that the release would have been created as you expected.

1. --dry-run mixes non-YAML information with the rendered templates. This means the data has to be cleaned up before being sent to tools like kubectl.
2. A --dry-run on upgrade can produce different YAML output than a --dry-run on install, and this can be confusing.
3. It contacts the Kubernetes API server for validation, which means Helm has to have Kubernetes credentials even if it is just used to --dry-run a release.
4. It also inserts information into the template engine that is cluster-specific. Because of this, the output of some rendering processes may be cluster-specific.

To remedy these problems, the Helm maintainers introduced a completely separate command: helm template.

### The helm template Command
While --dry-run is designed for debugging, helm template is designed to isolate the template rendering process of Helm from the installation or upgrade logic.

The template command performs the first four phases (load the chart, determine the values, render the templates, format to YAML). But it does this with a few additional caveats:

During helm template, Helm never contacts a remote Kubernetes server.

The template command always acts like an installation.

Template functions and directives that would normally require contacting a Kubernetes server will instead only return default data.

The chart only has access to default Kubernetes kinds.

Regarding the last item, helm template makes a notable simplifying assumption. Kubernetes servers support built-in kinds (Pod, Service, ConfigMap, and so on) as well as custom kinds generated by custom resource definitions (CRDs). When running an install or upgrade, Helm fetches those kinds from the Kubernetes server before processing the chart.

However, helm template does this step differently. When Helm is compiled, it is compiled against a particular version of Kubernetes. The Kubernetes libraries contain the list of built-in kinds for that release. Helm uses that built-in list instead of a list it fetches from the API server. For this reason, Helm does not have access to any CRDs during a helm template run, since CRDs are installed on the cluster and are not included in the Kubernetes libraries.

Sometimes you want to intercept the YAML, modify it with your own tool, and then load it into Kubernetes. Helm provides a way to execute this external tool without having to resort to using helm template. The flag --post-renderer on the install, upgrade, rollback, and template will cause Helm to send the YAML data to the command, and then read the results back into Helm. This is a great way to work with tools like Kustomize.

_**To summarize, helm template is a tool for rendering Helm charts into YAML, and the --dry-run flag is a tool for debugging installation and upgrade commands without loading the data into Kubernetes.**_

### Learning About a Release
To start, let’s revisit the five phases of a Helm installation from the previous section. They were:

1. Load the chart.
2. Parse the values.
3. Execute the templates.
4. Render the YAML.
5. Send it to Kubernetes.

The first four phases are primarily concerned with a local representation of the data. That is, Helm is doing all of the processing on the same computer that the helm command is run on.

During the last phase, though, Helm sends that data to Kubernetes. And then the two communicate back and forth until the release is either accepted or rejected.

During that fifth phase, Helm must monitor the state of the release. Moreover, since many individuals may be working on the same copy of that particular application installation, Helm needs to monitor the state in such a way that multiple users can see that information.

Helm provides this feature with release records.

### Release Records
Each time we upgrade that mysite installation, a new Secret will be created to track each release. In other words, a release record tracks each revision of an installation:

```
$ helm upgrade mysite bitnami/drupal
# Output omitted
$ helm upgrade mysite bitnami/drupal
# Output omitted
$ kubectl get secrets
NAME                           TYPE                                  DATA   AGE
default-token-g777k            kubernetes.io/service-account-token   3      8m43s
mysite-drupal                  Opaque                                1      5m3s
mysite-mariadb                 Opaque                                2      5m3s
sh.helm.release.v1.mysite.v1   helm.sh/release.v1                    1      5m3s
sh.helm.release.v1.mysite.v2   helm.sh/release.v1                    1      20s
sh.helm.release.v1.mysite.v3   helm.sh/release.v1                    1      8s
```
_**By default, Helm tracks up to ten revisions of each installation. Once an installation exceeds ten releases, Helm deletes the oldest release records until no more than the maximum remain.**_

```
apiVersion: v1
data:
  release: SDRzSUFBQU... # Lots of Base64-encoded data removed
kind: Secret
metadata:
  creationTimestamp: "2020-08-11T18:37:26Z"
  labels: 1
    modifiedAt: "1597171046"
    name: mysite
    owner: helm
    status: deployed
    version: "3"
  name: sh.helm.release.v1.mysite.v3
  namespace: default
  resourceVersion: "1991"
  selfLink: /api/v1/namespaces/default/secrets/sh.helm.release.v1.mysite.v3
  uid: cbb8b457-e331-467b-aa78-1e20360b5be6
type: helm.sh/release.v1
```
We can see, for instance, that this data describes the release named mysite, that its current revision number is 3, and the release is marked deployed. If we were to look at version 2, we would see the release status is superseded, which means that it has been replaced by a later version.
During the life cycle of a release, it can pass through several different statuses.
pending-install
Before sending the manifests to Kubernetes, Helm claims the installation by creating a release (marked version 1) whose status is set to pending-install.

deployed
As soon as Kubernetes accepts the manifest from Helm, Helm updates the release record, marking it as deployed.

pending-upgrade
When a Helm upgrade is begun, a new release is created for an installation (e.g., v2), and its status is set to pending-upgrade.

superseded
When an upgrade is run, the last deployed release is updated, marked as superseded, and the newly upgraded release is changed from pending-upgrade to deployed.

pending-rollback
If a rollback is created, a new release (e.g., v3) is created, and its status is set to pending-rollback until Kubernetes accepts the release manifest. Then it is marked deployed and the last release is marked superseded.

uninstalling
When a helm uninstall is executed, the most recent release is read and then its status is changed to uninstalling.

uninstalled
If history is preserved during deletion, then when the helm uninstall is complete, the last release’s status is changed to uninstalled.

failed
Finally, if during any operation, Kubernetes rejects a manifest submitted by Helm, Helm will mark that release failed.

### Using helm get notes
The helm get notes subcommand prints the release notes:
```
$ helm get notes mysite
NOTES:

*******************************************************************
*** PLEASE BE PATIENT: Drupal may take a few minutes to install ***
*******************************************************************

1. Get the Drupal URL:

  You should be able to access your new Drupal installation through

  http://drupal.local/
...
```
This output should look familiar, as helm install and helm upgrade both print the release notes at the end of a successful operation. But helm get notes provides a convenient way to grab these notes on demand. That is useful in cases where you’ve forgotten what the URL is to your Drupal site.

### Using helm get values
One useful subcommand is values. You can use this to see which values were supplied during the last release. In the previous section, we upgraded a WordPress installation and caused it to fail. We can see what values caused it to fail using helm get values:

```
$ helm get values wordpress
USER-SUPPLIED VALUES:
image:
  pullPolicy: NoSuchPolicy
```

We know that revision 2 was successful, but revision 3 failed. So we can take a look at the earlier values to see what changed:

```
$ helm get values wordpress --revision 2
USER-SUPPLIED VALUES:
image:
  tag: latest
```
```
$ helm get values wordpress --all
COMPUTED VALUES:
affinity: {}
allowEmptyPassword: true
allowOverrideNone: false
customHTAccessCM: null
customLivenessProbe: {}
customReadinessProbe: {}
externalDatabase:
  database: bitnami_wordpress
  host: localhost
  password: ""
  port: 3306
...
```
Although helm get values does not have a way of showing you the default values, you can see those with helm inspect values CHARTNAME. This inspects the chart itself (not the release) and prints out the documented default values.yaml file. Thus, we could use helm inspect values bitnami/wordpress to see the default configuration for the WordPress chart.

### Using helm get manifest
$ helm get manifest wordpress
# Source: wordpress/charts/mariadb/templates/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: wordpress-mariadb
  labels:
    app: "mariadb"
    chart: "mariadb-7.5.1"
    release: "wordpress"
    heritage: "Helm"
type: Opaque
...

### History and Rollbacks

$ helm history wordpress
REVISION UPDATED       STATUS     CHART             APP VER  DESCRIPTION
1        Wed Aug 12... superseded wordpress-9.3.11  5.4.2    Install complete
2        Wed Aug 12... deployed  	wordpress-9.3.11  5.4.2    Upgrade complete
3        Wed Aug 12... failed    	wordpress-9.3.11  5.4.2    Upgrade \
  "wordpress" failed: cannot patch "wordpress" with kind Deployment: \
  Deployment.apps "wordpress" is invalid: \
  spec.template.spec.containers[0].imagePullPolicy: Unsupported value: \
  "NoSuchPolicy": supported values: "Always", "IfNotPresent", "Never"

$ helm rollback wordpress 2
Rollback was a success! Happy Helming!

This command tells Helm to fetch the wordpress version 2 release, and resubmit that manifest to Kubernetes. A rollback does not restore to a previous snapshot of the cluster. Helm does not track enough information to do that. What it does is resubmit the previous configuration, and Kubernetes attempts to reset the resources to match.

REVISION  UPDATED       STATUS      CHART             APP VER  DESCRIPTION
1         Wed Aug 12... superseded  wordpress-9.3.11  5.4.2    Install complete
2         Wed Aug 12... superseded  wordpress-9.3.11  5.4.2    Upgrade complete
3         Wed Aug 12... failed      wordpress-9.3.11  5.4.2    Upgrade \
  "wordpress" failed: cannot patch "wordpress" with kind Deployment: \
  Deployment.apps "wordpress" is invalid: \
  spec.template.spec.containers[0].imagePullPolicy: Unsupported value: \
  "NoSuchPolicy": supported values: "Always", "IfNotPresent", "Never"
4         Wed Aug 12... deployed    wordpress-9.3.11  5.4.2    Rollback to 2


In the previous chapter, we saw that the helm uninstall command has a flag called --keep-history. Normally, a deletion event will destroy all release records associated with that installation. But when --keep-history is specified, you can see the history of an installation even after it has been deleted:

Note that the last release is now marked as uninstalled. When history is preserved, you can roll back a deleted installation:

One of the subtle dangers of the way Kubernetes works has to do with naming. Kubernetes assumes that names will have certain uniqueness properties. For example, a Deployment object must have a name unique within its namespace. That is, in the namespace mynamespace I cannot have two Deployments named myapp. But I can have a Deployment and a Pod each named myapp.

This has made certain tasks a little more complicated. For example, a CI system that automatically deploys things must be able to ensure that the name it gives these things is unique within the namespace. One approach to dealing with this issue is for Helm to provide a tool for generating a unique name. (Another approach is to always overwrite a name if it already exits. See the next section for that approach.)

Helm provides the --generate-name flag for helm install:

$ helm install bitnami/wordpress --generate-name
NAME: wordpress-1597689085
LAST DEPLOYED: Mon Aug 17 11:31:27 2020
NAMESPACE: default
STATUS: deployed
REVISION: 1
With the --generate-name flag, we no longer need to provide a name as the first argument to helm install. Helm generates a name based on a combination of the chart name and a timestamp. In the preceding output, we can see the name that was generated for us: wordpress-1597689085.

In Helm 2, “friendly names” were generated using adjectives and animal names. That was removed in Helm 3 due to complaints that release names were unprofessional. There is currently no way to re-enable this feature.

However, there is an additional flag that allows you to specify a naming template. The --name-template flag allows you do to something like this:

$ helm install bitnami/wordpress --generate-name \
  --name-template "foo-{{ randAlpha 9 | lower }}"
NAME: foo-yejpiyjmp
LAST DEPLOYED: Mon Aug 17 11:46:04 2020
NAMESPACE: default
In this example, we used the name template foo-{{ randAlpha 9 | lower }}. This uses the Helm template engine to generate a name for you. We’ll cover the Helm template engine in the next few chapters. But here’s what the name template does: The {{ and }} demarcate the beginning and end of a template. Inside of that template, we are calling the randAlpha function, asking for a 9-character random string from the a-z, A-Z range of characters. Then we are “piping” the results through a second function (lower) that lowercases everything.

Looking at the output of the earlier example, the result of {{ randAlpha 9 | lower }} was yejpiyjmp. So the result of the entire name template was foo-yejpiyjmp.

$ helm install drupal bitnami/drupal --namespace mynamespace
Error: create: failed to create: namespaces "mynamespace" not found

It fails because mynamespace has not already been created and Helm won’t automatically create a namespace. It won’t create one because namespaces are global, and the safe assumption is that when a namespace is created, it probably needs access controls (like RBACs) and other things assigned to it before it can be safely used in production. In short, it views silently creating a namespace as an opportunity for unintentionally creating a security hole.

$ helm install drupal bitnami/drupal --namespace mynamespace --create-namespace
NAME: drupal
LAST DEPLOYED: Mon Aug 17 11:59:29 2020
NAMESPACE: mynamespace
STATUS: deployed

By adding --create-namespace, we have indicated to Helm that we acknowledge that there may not be a namespace with that name already, and we just want one to be created. Be sure, of course, that if you use this flag on a production instance, you have other mechanisms for enforcing security on this new namespace.

There is not an analogous --delete-namespace on helm uninstall. And the reason for this falls out of Helm’s defensiveness regarding global objects. Once a namespace is created, any number of objects may be put in the namespace, not all of them managed by Helm. And when a namespace is deleted, all of the objects inside of that namespace are also deleted. So Helm does not automatically delete namespaces that were created with --create-namespace. To delete a namespace, use kubectl delete namespace (after making sure, of course, that no important objects exist in that namespace).

To facilitate this behavior, Helm maintainers added the --install flag to the helm upgrade command. The helm upgrade --install command will install a release if it does not exist already, or will upgrade a release if a release by that name is found. Underneath the hood, it works by querying Kubernetes for a release with the given name. If that release does not exist, it switches out of the upgrade logic and into the install logic.

**This command does introduce some danger, though. Helm has no way of establishing whether the name of the installation you provide to helm upgrade --install belongs to the release you intend to upgrade or just happens to be the named the same thing as the thing you want to install. Careless use of this command could result in overwriting one installation with another. This is why it is not the default behavior for Helm.**

The --wait flag modifies the behavior of the Helm client in a couple of ways. First, when Helm runs an installation, it remains active for a set window of time (modifiable with the --timeout flag) during which it watches Kubernetes. It polls the Kubernetes API server for information about all pod-running objects that were created by the chart. For example, DaemonSets, Deployments, and StatefulSets all create pods. So Helm with --wait will track such objects, waiting until the pods they create are marked as Running by Kubernetes.

In a normal install or upgrade, Helm marks a release as successful as soon as the Kubernetes API server accepts the manifests. This is similar to package managers that consider a package successfully installed as soon as the package contents are written to the correct storage locations.

But with --wait, the success criteria for an installation is modified. A chart is not considered successfully installed unless (1) the Kubernetes API server accepts the manifest and (2) all of the pods created by the chart reach the Running state before Helm’s timeout expires.

Thus, installs with --wait can fail for a wide variety of reasons, including network latency, a slow scheduler, busy nodes, slow image pulls, and outright failure of a container to start.

** Transient outages may result in Helm failures that are resolved by Kubernetes later. For example, a delayed image pull might result in a Helm release marked as failed, even though a few minutes later the image pull can complete and the application can be started.**

when used in automated systems (like CI), it may cause spurious failures. One recommendation for using --wait in CI is to use a long --timeout (five or ten minutes) to ensure that Kubernetes has time to resolve any transient failures.

A second strategy is to use the --atomic flag instead of the --wait flag. This flag causes the same behavior as --wait unless the release fails. Then, instead of marking the release as failed and exiting, it performs an automatic rollback to the last successful release. In automated systems, the --atomic flag is more resistent to outages, since it is less likely to have a failure as its end result. (Keep in mind, though, that there is no assurance that a rollback will be successful.)

Just as --wait can mark a release as a failure for transitive reasons that may be resolved by Kubernetes itself, --atomic may trigger an unnecessary rollback for the same reasons. Thus, it is recommended to use longer --timeout durations for --atomic, especially when used with CI systems.

Sometimes, though, Helm users want to make sure that the pods are restarted. That’s where the --force flag comes in. Instead of modifying the Deployment (or similar object), it will delete and re-create it. This forces Kubernetes to delete the old pods and create new ones. By design, using --force will cause downtime. While it is often only seconds of downtime, it is downtime nonetheless. It is recommended to only use --force when the situation clearly calls for it, not as a default option. For example, the core maintainers do not recommend using --force in CI pipelines that deploy to production.

Consider the case where you install a chart that creates one Kubernetes Secret. A new version of the chart is created, and it creates a second Secret. But partway through the installation, Helm encounters an error and marks the release a failure. It is possible for the second Secret to be left hanging. This situation is more likely to arise if --wait or --atomic are used, since those may fail after Kubernetes has accepted the manifests and created the resources.

The --cleanup-on-fail flag will attempt to fix this situation. On failure, it will request deletion on every object that was newly created during the upgrade. Using it may make it a little harder to debug (especially if the failure was a result of the newly created object), but it is useful if you do not want to risk having unused objects hanging around after a failure.

spurious
transitive
nuances

