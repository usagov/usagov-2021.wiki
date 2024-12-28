www.usa.gov, or "www," is a static web site behind a CDN.

DRAFT

```mermaid

C4Context
  title Public static website
  Boundary(internet, "Internet") {
    Person(publicUser, "Public web user")
    System(ExtSvc, "external service")
    Boundary(cloud_gov_boundary, "Cloud.gov boundary") {
      System(CDN, "CloudFront CDN (except in Dev)")
      Boundary(usagov_boundary, "USAgov org boundary") {
        Container(www_app, "WWW", "nginx", "reverse proxy")
	ContainerDb(s3, "S3 storage", "stores static web assets")
      }
    }
  }
  Rel(publicUser, CDN, "HTTPS", "GET,HEAD")
  Rel(CDN, www_app, "HTTPS")
  Rel(www_app, s3, "HTTPS")
  Rel(publicUser, ExtSvc, "HTTPS", "fetch/xhr")

```