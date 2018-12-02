#### **Welcome to the Tomcat Clustering Redis Session Manager wiki!**

Redis session manager is plug-gable one. It uses to store sessions into Redis for easy distribution of HTTP Requests across a cluster of Tomcat servers. Sessions are implemented as as non-sticky i.e, each request is forwarded to any server in round-robin manner.

The HTTP Requests session setAttribute(name, value) method stores the session into Redis (session attribute values must be Serializable) immediately and the session getAttribute(name) method request directly from Redis. Also, the inactive sessions has been removed based on the session time-out configuration.

Supports redis default, sentinel and cluster mode, based on the configuration.

Going forward, we no need to enable sticky session (JSESSIONID) in Load balancer.

![Tomcat Cluster :: Redis Session Manager](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/blob/master/src/main/resources/Tomcat-Clustering-Redis-Session-Manager.jpg)

![Session objects in Redis](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/blob/master/src/main/resources/Session-objects-in-Redis.jpg)

### Supports:
- Apache Tomcat 7
- Apache Tomcat 8
- Apache Tomcat 9

### Downloads:
- 3.x
     - [**3.0**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/3.0)
- 2.x
     - [**2.0.4**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/2.0.4)
     - [**2.0.3**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/2.0.3)
     - [**2.0.2**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/2.0.2)
     - [**2.0.1**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/2.0.1)
     - [**2.0**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/2.0)
- 1.x
     - [**1.1.1**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/1.1.1)
     - [**1.1**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/1.1)
     - [**1.0**](https://github.com/ran-jit/tomcat-cluster-redis-session-manager/releases/tag/1.0)
