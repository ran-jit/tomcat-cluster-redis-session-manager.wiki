#### **Welcome to the Tomcat Clustering Redis Session Manager wiki!**

Redis session manager is plug-gable one. It uses to store sessions into Redis for easy distribution of HTTP Requests across a cluster of Tomcat servers. Sessions are implemented as as non-sticky i.e, each request is forwarded to any server in round-robin manner.

The HTTP Requests session setAttribute(name, value) method stores the session into Redis (must be Serializable) immediately and the session getAttribute(name) method request directly from Redis. Also, the inactive sessions has been removed based on the session time-out configuration.

It supports, both single redis master and redis cluster based on the RedisDataCache.properties configuration.

Going forward, we no need to enable sticky session (JSESSIONID) in Load balancer.

![Tomcat Cluster :: Redis Session Manager](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/blob/master/resources/Tomcat%20Clustering%20-%20Redis%20Session%20Manager.jpg)

![Session objects in Redis](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/blob/master/resources/Session%20objects%20in%20Redis.jpg)

### [Downloads](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/wiki/Downloads)
* 1.1.1
* 1.1
* 1.0
