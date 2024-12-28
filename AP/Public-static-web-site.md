_Part of USAGov [[Architecture patterns]]_

www.usa.gov, or "www," is a static web site behind a CDN.

DRAFT

```mermaid

C4Context
  title Public static website
  Boundary(internet, "Internet", "the web") {
    Person(publicUser, "Public web user")
    System(ExtSvc, "external service", "examples include GA, tag manager, chat")
    Boundary(cloud_gov_boundary, "Cloud.gov", "") {
      System(CDN, "CloudFront CDN (except in Dev)", "cache, distribution")
      Boundary(usagov_boundary, "USAgov org boundary", "") {
        Container(www_app, "WWW", "nginx", "reverse proxy", "")
        ContainerDb(s3_storage, "S3 storage", "static web assets")
      }
    }
  }
  Rel(publicUser, CDN, "HTTPS", "GET,HEAD")
  Rel(CDN, www_app, "HTTPS")
  Rel(www_app, s3_storage, "HTTPS", "GET,HEAD")
  Rel(publicUser, ExtSvc, "HTTPS", "fetch/xhr")
  UpdateElementStyle(s3_storage, $bgColor="yellow", $fontColor="black")  
```