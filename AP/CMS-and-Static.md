_Part of USAGov [[Architecture patterns]]_

Combined WAF, Drupal CMS and Static site diagram, with redirects noted.

The [[Drupal CMS]] runs Drupal plus some additional services in order to build the static assets for the [[Public static web site]].



```mermaid

C4Context
  title Combined WAF, Drupal CMS, and Static site
  Boundary(internet, "", "") {
    Person(DrupalUser, "Web user")
      Boundary(waf_boundary, "nginx WAF", "") {
        Container(waf_app, "nginx WAF", "nginx", "modsecurity, forward proxy, REDIRECTS for non-www.usa.gov domains")
      }
      Boundary(cms_boundary, "CMS system", "") {
        Container(cms_app, "Drupal CMS", "drupal, nginx")
        ContainerDb(rds_database, "RDS", "Drupal data", "mySQL")
      }
      Boundary(www_boundary, "Static server (www)", "") {
        Container(www_app, "nginx WWW", "nginx", "forward proxy to S3, REDIRECTS for paths on www.usa.gov")
        ContainerDb(s3_storage, "S3 storage", "static web assets")
      }
  }
  Rel(DrupalUser, waf_app, "", "")
  Rel(cms_app, rds_database, "", "")
  Rel(www_app, s3_storage, "", "")
  Rel(waf_app, cms_app, "", "")
  Rel(waf_app, www_app, "", "")
  Rel(cms_boundary, www_boundary, "PUBLISHES TO", "")
  UpdateRelStyle(DrupalUser, cms_app, $offsetX="-20", $offsetY="-180")
  UpdateElementStyle(s3_storage, $bgColor="yellow", $fontColor="black")
  UpdateLayoutConfig($c4ShapeInRow="2")

```
