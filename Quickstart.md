### Include Dynks in project

Dynks binaries are distributed through Maven Central. The latest version number is: 

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.jszczepankiewicz/dynks/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.jszczepankiewicz/dynks)

##### Maven
```xml
<dependency>
    <groupId>com.github.jszczepankiewicz</groupId>
    <artifactId>dynks</artifactId>
    <version>0.9.8</version>
</dependency>
```
##### Gradle
```
compile 'com.github.jszczepankiewicz:dynks:0.9.8'
```
### Add caching filter to your application
We need to add dynks servlet filter to web application and add mapping to that using standard servlet filter mapping in `web.xml`. Example mapping:

```xml
<filter>
    <filter-name>CachingFilter</filter-name>
    <filter-class>dynks.http.CachingFilter</filter-class>
</filter>

<filter-mapping>
    <filter-name>CachingFilter</filter-name>
    <url-pattern>/api/*</url-pattern>
</filter-mapping>
```

Please observe that above mapping in filter does NOT automatically make all calls to `/api/*` as cacheable. It only makes calls to `/api/*` visible to caching filter. By default all calls invoked through caching filter **are proxied without caching**. This adds very tiny overhead thus it is recommended to add filter mapping very selective to omit filter logic execution for calls that will never be cached.

### Configure caching filter
Now we should have dependencies added and servlet filter activated. Next step is to specify connection pool to Redis server and configure caching regions. Dynks is using [Typesafe Config](https://github.com/typesafehub/config) library to load configuration.

Example configuration to be put under `[warfile]/WEB-INF/classes/dynks.conf`:

```
dynks{  
  namespace = "xyz"
  
  redis{
    host = "localhost"
    port = 6379    
  }

  regions = [
    {
      id = "bestsellers"
      ttl = 30m
      pattern = "/myapp/api/v1/bestsellers/{D}"
    }
    {
      id = "authors"      
      pattern = "/myapp/api/v1/authors/{D}"
    }
  ]
}
```
Please observe that namespace xyz will be used when storing to redis. You should change that to something meaningful in your project to separate cache entries put in redis by servlet filter from other entries.
Additionally the following configuration is used:
* all GET requests to `/myapp/api/v1/bestsellers/{D}` where {D} denotes non empty numeric value will be cached, attached to **bestsellers ** region and 
