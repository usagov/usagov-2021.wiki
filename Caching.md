Drupal's caching system stores reusable bits of content or configuration. In particular, it caches rendered pages and elements that go into rendering pages, like menus. The functioning and performance of this cache have a big effect on whether static site generation works correctly and how long it takes.

Here's a brief overview of what is meant by "the Drupal cache": https://www.drupal.org/docs/user_guide/en/prevent-cache.html

By default, Drupal stores its cache in the same relational database it uses for content and configuration. There are good reasons to move to another cache "back end":

 - Faster performance
 - Fewer database transactions to log
 - Remove risk of filling the allocated storage of an RDS instance due to cache data
 - Decrease the amount of RDS storage we use and prevent unexpected growth of the database beyond the storage we've allocated to it

### Why change?

The database can become a bottleneck for a high-volume Drupal site. Our CMS is not a high-volume Drupal site, but we do peform "heavy" cache activity during static site generation. This means we have spurts of activity that are very consistent. We need static site generation to complete in a reasonable period of time (under 10 minutes, which at last we have achieved),

When we embarked on this change, we were using large RDS instances (cloud.gov's `xlarge` offerings), solely for faster performance during static site generation. We've inferred that these are providing twice as many database connections as the smaller instances. We would like to dial those back down to `small` instances.

In our case, logging is a big consideration. If we log every SQL query run in our RDS database, the cache-related queries will be immense ... and they are not useful. We *might* be required to save logs of every database query in the future, although I hope not!

Performance is a lesser consideration only because our Drupal site is not public-facing, so we don't expect the kind of traffic that would overwhelm it.

In summary, the goals are:
* Use smaller, less expensive RDS instances
* Stop uselessly logging every cache operation in the database logs
* Maintain current performance of static site generator (or improve on it)

>### Developers beware
>
>We currently deploy multiple CMS instances in production, but only one in dev, stage, and local environments. Because of this, we need to be especially alert to a couple of potential problems we might otherwise miss until our code hit production:
>
> **Inconsistent caches**: If each CMS instance maintains its own local cache, updates made on one will *not* be reflected in the other's cache. This can be subtle in development, because not everything is cached, *especially not for a logged-in user*.
>
> **Caching of instance-specific data**: As explained in [this tutorial](https://www.fomfus.com/articles/how-to-create-a-drupal-8-project-for-heroku-part-1/#:~:text=The%20reason%20why%20the%20data%20cache%20bin%20is%20set%20to%20use%20PHP%20cache%20backend%20is%20that%20CSS%20and%20JS%20aggregation%20is), Drupal maintains a cache of which aggregated css and js files it has created locally. In this particular case, we actually *want* the cache on each instance to reflect just the state of that instance.


## Caching to the database (default)

This is the configuration we launched with. We have:

* Multiple CMS instances running the same Drupal code
* A single RDS instance storing the site's persistent data
* The same RDS instance stores Drupal's cache data

The single RDS instance is important here -- it's why an update made via CMS-0 shows up when the next request comes through CMS-1.


```mermaid
C4Context
  title Drupal caching to RDS Database
    Person(User, "Web requests")

  Boundary(usagov_boundary, "USAgov org boundary", "") {
    Boundary(cms_app, "cms.usa.gov", "") {
      Container(cms_router, "router")
      Boundary(cms_instance_boundary, "", "") {
        Container(cms_instance_0, "CMS-0", "drupal")
        Container(cms_instance_1, "CMS-1", "drupal")
      }
    }
    Boundary(brokered_services, "cloud.gov brokered services", "") {
    ContainerDb(rds_database, "RDS", "", "mySQL")
    }
  }
  Rel(User, cms_router, "HTTPS", "")
  Rel(cms_router, cms_instance_0, "", "")
  Rel(cms_router, cms_instance_1, "", "")
  Rel(cms_instance_0, rds_database, "Data / CACHE", "read/write")
  Rel(cms_instance_1, rds_database, "Data / CACHE", "read/write")
  UpdateElementStyle(cms_router, $bgColor="yellow", $fontColor="black")
  UpdateLayoutConfig($c4ShapeInRow="2")
```


## Caching to cloud.gov-brokered redis
This is an option we tested but did not choose to use because performance was significantly worse with this setup. (This was unexpected, details are below.)

* Multiple CMS instances running the same Drupal code
* A single RDS instance storing the site's persistent data
* All CMS instances use an elasticache-redis brokered service for cache

```mermaid
C4Context
  title Drupal caching to Elasticache-Redis service
    Person(User, "Web requests")

  Boundary(usagov_boundary, "USAgov org boundary", "") {
    Boundary(cms_app, "cms.usa.gov", "") {
      Container(cms_router, "router")
      Boundary(cms_instance_boundary, "", "") {
        Container(cms_instance_0, "CMS-0", "drupal")
        Container(cms_instance_1, "CMS-1", "drupal")
      }
    }
    Boundary(brokered_services, "cloud.gov brokered services", "") {
    ContainerDb(rds_database, "RDS", "", "mySQL")
    ContainerDb(redis, "ElasticacheRedis", "", "")
    }
  }
  Rel(User, cms_router, "HTTPS", "")
  Rel(cms_router, cms_instance_0, "", "")
  Rel(cms_router, cms_instance_1, "", "")
  Rel(cms_instance_0, rds_database, "Data", "read/write")
  Rel(cms_instance_1, rds_database, "Data", "read/write")
  Rel(cms_instance_0, redis, "CACHE", "read/write")
  Rel(cms_instance_1, redis, "CACHE", "read/write")
  UpdateElementStyle(cms_router, $bgColor="yellow", $fontColor="black")
  UpdateElementStyle(redis, $bgColor="orange", $fontColor="black")
  UpdateLayoutConfig($c4ShapeInRow="2")
```
### The good

This was pretty straightforward to set up and using the cloud.gov-brokered service takes a fair bit of work off our plates.

The Drupal contributed module, [Redis](https://www.drupal.org/project/redis), is popular and solid. The configuration updated smoothly in a single deployment (unlike the Memcache module, which requires you to enable the module before you update settings to use it).

As with the original configuration, we have a single cache service -- Redis is designed to use multiple cache servers "under the hood," but it abstracts that problem away so we don't have to worry about it.

### The bad

This was expected to be faster than using the MySQL database for caching, but it was actually slower! After observing several Tome runs, it became clear that we were missing out on the parallelization that we get when using the "xlarge" RDS instances:

Typical numbers with MySQL RDS used for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 3.23s  | processing time |
| real | 7m 50.65s  | wall-clock time |
| real/user | 56%   |                 |



Typical numbers with Elasticache-redis used for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 21.72s | processing time |
| real | 12m 43.89s | wall-clock time |
| real/user | 87% |   |

### The implementation

This uses:

* The cloud.gov-brokered [AWS Elasticache Redis service](https://cloud.gov/docs/services/aws-elasticache/). I tried several of the available options and did not see a performance difference.
* The Drupal contributed module [Redis](https://www.drupal.org/project/redis)
* PHPRedis. The Redis module also supports predis but I did not test that.
* *For local dev*, a redis container is added to the docker-compose setup. The redis container performed well!

The code for this setup is on the USAGOV-2110-redis-cache branch. ([Comparison of the redis branch to the dev branch](https://github.com/usagov/usagov-2021/compare/dev...USAGOV-2110-redis-cache).) While working on this, I discovered a few subtle things:
* You need to explicitly set the following in `php.ini`:
  ```
  redis.pconnect.pooling_enabled=1
  redis.pconnect.connection_limit=5
  ```
  These settings made a big improvement to performance, which was actually slower in wall-clock time without them. AWS's example shows a `connection_limit` of 10, and after trying larger and smaller numbers, I settled on 5 as being better.
  See: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/BestPractices.Clients.Redis.Connections.html

* I chose to have the CMS app select the cache service by tag rather than name. This would facilitate swapping services, perhaps to perform an upgrade.

* The additional code in settings.php looks a little intimidating. Rest assured it's pretty much verbatim from the Redis module's instructions!

> Not accounted for in the code: you need to set up an elasticache-redis service and tag it "cache-service".

### Maybe don't count it out for the future!

Untried and future possibilities:

* Using predis instead of PHPRedis
* Better Elasticache offerings from cloud.gov. There is a github issue "[Add new Elasticache plan for production workloads](https://github.com/cloud-gov/aws-broker/issues/387)" which notes that the current offerings don't support cluster mode.


## Caching to memcache

TODO

```mermaid
C4Context
  title Drupal caching to Memcache
    Person(User, "Web requests")

  Boundary(usagov_boundary, "USAgov org boundary", "") {
    Boundary(cms_app, "cms.usa.gov", "") {
      Container(cms_router, "router")
      Boundary(cms_instance_boundary, "", "") {
        Container(cms_instance_0, "CMS-0", "drupal")
        Container(cms_instance_1, "CMS-1", "drupal")
      }
    }
    Boundary(brokered_services, "cloud.gov brokered services", "") {
    ContainerDb(rds_database, "RDS", "", "mySQL")
    }
    Boundary(fake_boundary, "", "") {
    Boundary(memcache_app_0, "memcache0-SPACE-usagov.apps.internal", "") {
      ContainerDb(memcache_instance_0, "Memcache-0", "memcache")
    }
    Boundary(memcache_app_1, memcache1-SPACE-usagov.apps.internal", "") {
      ContainerDb(memcache_instance_1, "Memcache-1", "memcache")
    }
    }
  }
  Rel(User, cms_router, "HTTPS", "")
  Rel(cms_router, cms_instance_0, "", "")
  Rel(cms_router, cms_instance_1, "", "")
  Rel(cms_instance_0, rds_database, "Data", "read/write")
  Rel(cms_instance_1, rds_database, "Data", "read/write")
  Rel(cms_instance_0, memcache_instance_0, "CACHE", "read/write")
  Rel(cms_instance_1, memcache_instance_0, "CACHE", "read/write")
  Rel(cms_instance_0, memcache_instance_1, "CACHE", "read/write")
  Rel(cms_instance_1, memcache_instance_1, "CACHE", "read/write")
  UpdateElementStyle(cms_router, $bgColor="yellow", $fontColor="black")
  UpdateElementStyle(fake_boundary, $borderColor="white")
  UpdateLayoutConfig($c4ShapeInRow="2")
```