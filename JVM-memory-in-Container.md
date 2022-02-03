Promptly Return Unused Committed Memory from G1
https://openjdk.java.net/jeps/346

https://thomas.preissler.me/blog/2021/05/02/release-memory-back-to-the-os-with-java-11


해당 작업은 kafka consume을 해서 필요한 정보를 레디스에서 읽어서 다시 producing 하는 배치임.
메모리 사용량이 100% 라는 얼럿이 배치가 동작할 때마다 발생
helm 설정
resources:
  heap:
    xms: 256m
    xmx: 16g
  requests:
    cpu: 1.6
    memory: 256Mi
  limits:
    cpu: 8
    memory: 16Gi

n2c container limit
cpu: 8
memory: 16Gi
n2c pod limit
cpu: 16
memory: 16Gi

셋팅상 같은 16G를 쓰는게 가능함.
첫번째 문제는 셋팅을 container limit과 동일하게 max heap size 를 설정한거임.
JVM memory = Heap memory+ Metaspace + CodeCache + (ThreadStackSize * Number of Threads) + DirectByteBuffers + Jvm-native
JVM heap 관련 가이드로는 heap size로 75% 정도로 하고 있음.
해결 방안으로 xmx를 줄이는 게 해결 방법이 될 수 있음.
하지만 container의 limit에 따라 매번 계산해서 정해 줘야 함.
다른 방법으로는 container memory의 용량에 따른 비율로 조절이 가능함. 이 때 정확하게 동작하지 않을 수 있음을 발견

Kubernetes는 Linux Container를 기반으로 동작한다.
Linux Container는 리소스(CPU, memory, filesystem, network, etc)에 대한 isolation을 지원한다. (cgroups - abbreviated from control groups)
top, free, ps, JVM은 이러한 Linux Container 안에서 동작하게 최적화가 안 되었다.
예를 들어 pod의 memory가 10G이고 container의 limit을 100M 으로 해서 xmx를 설정 안하고 JVM을 동작시키면 JVM은 MaxHeapSize를 2.5G 까지 쓸 수 있게 된다고 셋팅되어서 100M을 넘어서 할당하려고 시도하고 따라서 OOM이 발생한다.
(default JVM 9 ergonomic page says about "maximum heap size". It says that it will be 1/4 of the physical memory.)
해결 방법
1. xmx는 RAM + SWAP 영역이니 Container의 memory limit에 맟춰서 셋팅한다. 일반적으로 kubenetes는 swap = 0으로 해서 동작하므로 위 경우 xmx=100M 으로 하면 동작한다.
2.Java 8u191+ and 10+ 부터 JVM cgroups를 지원해서 Linux Container에 최적화 옵션이 들어감. JVM upgrade 및 아래 옵션 추가
FROM reg.navercorp.com/base/centos7/jdk:11.0.11.x64-210623-2826054
 -XX:+UseContainerSupport -XX:MinRAMPercentage=50.0 -XX:MaxRAMPercentage=80.0

https://developers.redhat.com/blog/2017/03/14/java-inside-docker
https://en.wikipedia.org/wiki/Cgroups
https://medium.com/adorsys/usecontainersupport-to-the-rescue-e77d6cfea712
