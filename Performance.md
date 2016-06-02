Performance Engineering
===================

Tools
-------------
- [VisualVM](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jvisualvm.html)
- [Gatling](http://gatling.io)

Computing Resources
-------------
```
$ nproc 
1

$ cat /proc/meminfo | grep MemTotal
MemTotal:        1884384 kB

$ uname -m
x86_64

$ cat /etc/centos-release
CentOS Linux release 7.2.1511 (Core) 

$ echo $CATALINA_OPTS
-Xms512M -Xmx1G
```

Tomcat 7 settings
-------------
```
$ java -version
java version "1.8.0_91"
Java(TM) SE Runtime Environment (build 1.8.0_91-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)

$ echo $CATALINA_OPTS
-Xms512M -Xmx1G
```

Connection settings (`$CATALINA_HOME/conf/server.xml`): **default**
```
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
```


Performance Test Results
-------------

| CPU count | requests/sec | response time | screenshot | Gatling report |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 100 | 6 ms | [<img src="images/1CPU___100_users___10_min.png" width="50%" height="50%"/>](images/1CPU___100_users___10_min.png) | <a href="gatling-rep/simulation___1CPU___100_users___10_min.zip" >download</a> |
| 1 | 250 | 35000 ms<br/>(33% failed) | [<img src="images/1CPU___250_users___10_min.png" width="50%" height="50%"/>](images/1CPU___100_users___10_min.png) | <a href="gatling-rep/simulation___1CPU___250_users___10_min.zip" >download</a> |
| <span style="color:red">2</span> | 500 | 380 ms | [<img src="images/2CPU___500_users___10_min.png" width="50%" height="50%"/>](images/1CPU___100_users___10_min.png) | <a href="gatling-rep/simulation___2CPU___500_users___10_min.zip" >download</a> |

VisualVM CPU/RAM consumption
-------------

2 CPUs, 500 users/sec, 10 min

![2 CPUs, 500 users/sec](images/VisualVM___2CPU___500_users___10_min.png)


VisualVM CPU sampler report
-------------

2 CPUs, 500 users/sec

![2 CPUs, 500 users/sec](images/CPU_sampler.png)

