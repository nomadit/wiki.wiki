cgroups (abbreviated from control groups) is a Linux kernel feature that limits, accounts for, and isolates the resource usage(CPU, memory, disk I/O, network, etc) of a collection of proccesses.
Engineers at Google (primarily Paul Menage and Rohit Seth) started the work on this feature in 2006 under the name "process containers".[1] In late 2007, the nomenclature changed to "control groups" to avoid confusion caused by multiple meanings of the term "container" in the Linux kernel context, and the control groups functionality was merged into the Linux kernel mainline in kernel version 2.6.24, which was released in January 2008.[2] Since then, developers have added many new features and controllers, such as support for kern in 2014,[3] firewalling,[4] and unified hierarchy.[5] cgroup v2 was merged in Linux kernel 4.5 with significant changes to the interface and internal functionality.
https://en.wikipedia.org/wiki/Cgroups

### TLDR Understanding the new cgroups v2 API
There are currently 12 cgroup controllers in cgroups v1.
Reason to redesign is inconsistencies in API and behavior:
```
…number of inconsistencies and a lot of chaos. 
For example, when creating subgroups (cgroups within cgroups), 
several cgroup controllers propagate parameters to their immediate subgroups, 
while other controllers do not.
```
![v1 vs v2](https://miro.medium.com/max/1114/1*P7ZLLF_F4TMgGfaJ2XIfuQ.png)

Cgroups v2 declared non-experimental since kernel 4.5 (March 2016!)

Systemd uses cgroups for service management, not resource management, many years now — each systemd service is mapped to a separate control group, grouped into three “slices”: system.slice — default place for all system services, the user.slice for all user sessions, and the machine.slice for virtual machines and Linux containers. Each system service resides within it’s own slice inside the system one. Like, `/system.slice/httpd.service`, for example, for Apache.

In cgroups v1, you could assign threads of the same process to different cgroups
but this is not possible in cgroups v2.

Not all 12 controllers avail in v2: /sys/fs/cgroup2/cgroup.controllers shows the supported controllers.

The main difference (imho)
* In inroups v2, you can only create subgroups in a single hierarchy.
* In cgroups v2 you can attach processes only to leaves of the hierarchy. You cannot attach a process to an internal subgroup if it has any controller enabled. The reason behind this rule is that processes in a given subgroup competing for resources with threads attached to its parent group create significant implementation difficulties.
* In cgroups v1, a process can belong to many subgroups, if those subgroups are in different hierarchies with different controllers attached. But, because belonging to more than one subgroup made it difficult to disambiguate subgroup membership, in cgroups v2, a process can belong only to a single subgroup.

![](https://miro.medium.com/max/1118/0*d1V_xj8qe-X1uq0-.jpg)

https://medium.com/some-tldrs/tldr-understanding-the-new-control-groups-api-by-rami-rosen-980df476f633#:~:text=The%20main%20difference%20(imho),to%20leaves%20of%20the%20hierarchy.&text=In%20cgroups%20v1%2C%20a%20process,hierarchies%20with%20different%20controllers%20attached.

https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html#multiple-hierarchies

account 어원 : 가까이서 수를 세다. 돈을 세어본 뒤 책임지고 맡아두는 것에서 출발해서 책임지고 맡아두는 것에서 출발해 은행계좌, 회계장부로 뜻이 확장됨
누군가가 큰 돈을 맡기고 그 것에 대해서 주변의 누군가가 그 돈이 대체 어디서 났는지 궁금할 수 있다. 그래서 맡아둔 돈에 대해 설명하는 것에서 출발하여 이야기하다, 설명하다라는 뜻을 가지고 있다.
설명하다
If you were home, how do you account for the fact that Aiden saw you at the bar?
해명하다와 같은 어감을 가지기도 한다.
We need you to account for your whereabouts after last night's final match sir.

이유가 되다
If it's true that he was taking drugs, that would account for his strange behavior.
These new features account for the vacuum cleaner's higher price.
진공 청소기

차지하다
Women now account for 48% of the workforce.
노동인구의

고려하다
You failed to account for the fact most of the residents are poor.
주민


