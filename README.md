![Document Manager — DOCUMENT WORKFLOWS](docs/portfolio/cover.svg)

# Enterprise Document Manager

`Java` &nbsp; `Spring Boot` &nbsp; `PostgreSQL`

A document-management project exploring uploads, metadata search, access permissions, download workflows and server-rendered views.

[Explore the source](#explore-the-source) · [Local development](#local-development) · [Portfolio](https://github.com/regvedpande)

---

## At a glance

| Backend showcase | What to explore |
| :--- | :--- |
| **Document metadata** | Upload and download |
| **Permission model** | See the implementation and project-specific notes below. |

## Explore the source

- [`document-management/src/main/java/com/example/document_management/controller`](document-management/src/main/java/com/example/document_management/controller)
- [`document-management/src/main/java/com/example/document_management/service`](document-management/src/main/java/com/example/document_management/service)
- [`document-management/src/main/java/com/example/document_management/security`](document-management/src/main/java/com/example/document_management/security)
- [`document-management/src/main/java/com/example/document_management/entity`](document-management/src/main/java/com/example/document_management/entity)
- [`document-management/pom.xml`](document-management/pom.xml)

## Local development

```bash
cd document-management
./mvnw spring-boot:run
```

Configure a development PostgreSQL database and security settings locally. Test access checks with synthetic files; not a production security certification.

---

<sub>Regved Pande · [Engineering portfolio](https://github.com/regvedpande)</sub>
