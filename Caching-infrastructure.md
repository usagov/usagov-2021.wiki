Drupal's caching system stores reusable bits of content or configuration. In particular, it caches rendered pages and elements that go into rendering pages, like menus. The functioning and performance of this cache have a big effect on whether static site generation works correctly and how long it takes.

Here's a brief overview of what is meant by "the Drupal cache": https://www.drupal.org/docs/user_guide/en/prevent-cache.html

By default, Drupal stores its cache in the same relational database it uses for content and configuration. There are good reasons to move to another cache "back end":

 - Faster performance
 - Fewer database transactions to log
 - Remove risk of filling the allocated storage of an RDS instance due to cache data
 - Decrease the amount of RDS storage we use and prevent unexpected growth of the database beyond the storage we've allocated to it


### Why c, see below)hange?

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
  Rel(User, cms_router, "HTTPS", "")
  Rel(cms_router, cms_instance_0, "", "")
  Rel(cms_router, cms_instance_1, "", "")
  Rel(c, see below)ms_instance_0, rds_database, "Data / CACHE", "read/write")
  Rel(cms_instance_1, rds_database, "Data / CACHE", "read/write")
  UpdateElementStyle(cms_router, $bgColor="yellow", $fontColor="black")
  UpdateLayoutConfig($c4ShapeInRow="2")
```

## Caching to cloud.gov-brokered redis (USAGov does this)

* Implemented in USAGOV-2110.*

* Multiple CMS instances running the same Drupal code
* A single RDS instance storing the site's persistent data
* All CMS instances use an elasticache-redis brokered service for cache

```mermaid
C4Context
  title Drupal caching to Elasticache-Redis service
  Person(User, "Web requests")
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

The Drupal contributed module, [Redis](https://www.drupal.org/project/redis), is popular and solid. The configuration updated smoothly in a single deployment (unlike the Memcache module, which requires you to enable the module before you update settings to use it).

As with the original configuration, we have a single cache service -- Redis is designed to use multiple cache servers "under the hood," but it abstracts that problem away so we don't have to worry about it.
, see below)
We'll downgrade the RDS instance from an `xlarge-gp-mysql` to `small-mysql` and will use the `3node-large` redis plan. The `large` plans seem to get us more connections (and thus some parallel processing); while the performance difference between the 3node-large and 5node-large plans is small enough that it might not be real. (See the [Performance testing results](#performance-testing-results) below.)

### The implementation

This uses:

* The cloud.gov-brokered [AWS Elasticache Redis service](https://cloud.gov/docs/services/aws-elasticache/).
* The Drupal contributed module [Redis](https://www.drupal.org/project/redis)
* The php `predis` package. The Redis module also supports PHPRedis, but that performed badly (more below).
* *For local dev*, a redis container is added to the docker-compose setup.

The code for this setup is on the `USAGOV-2110-using-predis` branch.

This was pretty straightforward to set up and using the cloud.gov-brokered service takes a fair bit of work off our plates.

Software additions and configuration:
* Via composer.json:
  * php `predis` package
  * Drupal Redis module `drupal/redis`
  * Two `drupal/redis` patches:
    * Support TLS (this simply provides a way for the `drupal/redis` configuration to indicate to `predis` that TLS is desired)
    * Handle missing Redis `CONFIG` command gracefully (AWS disables `CONFIG`).
* Drupal `settings.php`: recognize presence of a service tagged `cache-service` and, if present, use it as the default cache backend. (If this service is not present, it will default to the database backend.)
  * The additional code in settings.php looks a little intimidating. Rest assured it's pretty much verbatim from the Drupal Redis module's instructions!
* `deploy-services` script deploys an `aws-elasticache-redis` service under the name "cache-service"
* `deploy-cms` binds the `cache-service` service, if present, to the `cms` app
* a couple of `redis.pconnect` settings in `php.ini`

Note that provisioning a new `aws-redis-elasticache` service takes a significant period of time, similar to provisioning an RDS database instance.

Unlike the RDS service, the Elasticache Redis service cannot be upgraded directly (at this time). If we need to upgrade the redis version or simply choose another plan, the way to do that is to create a new `aws-elasticache-redis` service and switch to that.

### Performance testing results

Performance was tested by deploying to dev and gathering the times the `tome-sync.sh` script reported for the initial run of tome following deployment. Since we always clear the cache after deploying, this gives us a comparable situation across deployments *provided* that system load is similar.

`tome-sync.sh` uses the `time` command, which reports both time elapsed as `real` and processing time as `user`. What we're most concerned about is the `real`, or wall-clock, time. We're typically seeing 6-8-minute times with the RDS-only setup, using the `xlarge-gp-mysql` instance size.

I'm calling out the `real/user` ratio in these because it provides a hint as to whether we're bottlenecked on connections.

Typical numbers with MySQL RDS, `xlarge-gp-mysql` used for cache as well as persistent data:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 3.23s  | processing time |
| real | 7m 50.65s  | wall-clock time |
| real/user | 56%   |                 |


With MySQL RDS, `xlarge-gp-mysql` for persistent data, `redis-5node` redis for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 15m 8.30s  | processing time |
| real | 10m 44.95s | wall-clock time |
| real/user | 71%   |                 |


With MySQL RDS, `small-mysql` for persistent data, `redis-5node` redis for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 55.19s | processing time |
| real | 11m 43.06s | wall-clock time |
| real/user | 79%   |                 |


With MySQL RDS, `small-mysql` for persistent data, `redis-5node-large` redis for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 15m 10.28s | processing time |
| real | 07m 26.75s | wall-clock time |
| real/user | 49%   |                 |

With MySQL RDS, `small-mysql` for persistent data, `redis-3node-large` redis for cache:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 22.41s | processing time |
| real | 08m 42.41s | wall-clock time |
| real/user | 61%   |                 |

Another run with MySQL RDS, `small-mysql` for persistent data, `redis-3node-large` redis for cache::
|      |            | notes           |
|------|------------|-----------------|
| user | 15m 34.87s | processing time |
| real | 07m 57.95s | wall-clock time |
| real/user | 51%   |                 |


#### PHPRedis was much less performant in the cloud (networked) case:
Typical numbers with Elasticache-redis used for cache and `xlarge-gp-mysql` database, with PHPRedis were actually slower than RDS-only, which is why we won't be using PHPRedis:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 21.72s | processing time |
| real | 12m 43.89s | wall-clock time |
| real/user | 87%   |                 |

And a single test using the `small-mysql` RDS instance and `redis-3node-large` cluster with PHPRedis:
|      |            | notes           |
|------|------------|-----------------|
| user | 14m 02.64s | processing time |
| real | 10m 02.29s | wall-clock time |
| real/user | 71%   |                 |



### Things to keep an eye on:

* Better Elasticache offerings from cloud.gov. There is a github issue "[Add new Elasticache plan for production workloads](https://github.com/cloud-gov/aws-broker/issues/387)" which notes that the current offerings don't support cluster mode.
  * [Drupal/Redis work in progress to support cluster mode](https://www.drupal.org/project/redis/issues/2900947).  
* The `drupal/redis` patches. Ideally they, or something equivalent, will be merged into the main line:
  * [Support TLS for Predis](https://www.drupal.org/project/redis/issues/3004561)
  * [Azure/AWS: Take into account CONFIG command may not work](https://www.drupal.org/project/redis/issues/3173988)
* Everything out there says PHP Redis is faster than predis, but the tests above show the opposite. It's probably worth re-evaluating the two PHP options whenever making significant changes. 


## Caching to memcache (decided against this) 

Memcache is another popular caching solution. I (@akf) explored this. It doesn't currently make sense in the cloud.gov environment because they don't provide a brokered service (as with Redis, this would be an AWS Elasticache service). Nonetheless, the work-in-progress for this lives on the [USAGOV-2110-memcached](https://github.com/usagov/usagov-2021/compare/dev...USAGOV-2110-memcached) branch.

Disadvantages:
* No current cloud.gov support
* Local memcached (that is, memcached running on the same instance as Drupal) is not an option when multiple instances are deployed.
* `drupal/memcached` module must be enabled on a site *before* it can be specified as a cache backend in settings.php. This is just awkward.

It probably doesn't make sense to belabor this approach -- we're much better off using an Elasticache solution than cobbling together our own caching services. It's easy enough to launch memcached running on a singleton instance, but much more complicated to handle availability without introducing an opportunity to serve should-have-been-invalidated cache data.
