Drupal's caching system stores reusable bits of content or configuration. In particular, it caches rendered pages and elements that go into rendering pages, like menus. The functioning and performance of this cache have a big effect on whether static site generation works correctly and how long it takes.

Here's a brief overview of what is meant by "the Drupal cache": https://www.drupal.org/docs/user_guide/en/prevent-cache.html

By default, Drupal stores its cache in the same relational database it uses for content and configuration. There are good reasons to move to another cache "back end":

 - Faster performance
 - Fewer database transactions to log
 - Decrease the amount of RDS storage we use and prevent unexpected growth of the database beyond the storage we've allocated to it

In our case, logging is a big consideration. If we log every SQL query run in our RDS database, the cache-related queries will be immense ... and they are not useful. Performance is a lesser consideration only because our Drupal site is not public-facing, so we don't expect the kind of traffic that would overwhelm it.

> **Note**: we currently deploy multiple CMS instances in production, but only one in dev, stage, and local environments. Because of this, we need to be especially alert to a couple of potential problems we might otherwise miss until our code hit production:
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


## Caching to memcache



TODO
