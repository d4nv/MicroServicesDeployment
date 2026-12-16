# MicroServicesDeployment

CICD1 Lab 8 - deploying the Catalog and Order microservices from GHCR using only a Compose file.
This repo has no Java code, Maven or Dockerfiles, just `compose-deploy.yaml`.

## Images used

- `ghcr.io/d4nv/cicd1-catalog-service:lab8`
- `ghcr.io/d4nv/cicd1-order-service:lab8`

Both images are built and pushed by GitHub Actions (`publish-image.yml`) on the lab8 branch of each service repo.

## How to run

```
docker compose -f compose-deploy.yaml pull
docker compose -f compose-deploy.yaml up -d
```

- Catalog Swagger: http://localhost:8081/swagger-ui/index.html
- Order Swagger: http://localhost:8082/swagger-ui/index.html

To stop it use `docker compose -f compose-deploy.yaml down` (not `down -v`, that deletes the catalog volume).

## What I tested

1. Created a product in Catalog with `POST /products` -> `{"id":1,"name":"Lab 8 Keyboard","price":49.99}`
2. Called Order `GET /orders/test-catalog/1` -> 200 with the same product, so Order got it from Catalog through Feign.
3. Ran `down` then `up -d` again and `GET /products/1` still returned the product, so the `catalog_data` volume kept the H2 database.

## Screenshots

### GHCR packages

Catalog package:

![Catalog GHCR package](screenshots/ghcr-catalog-package.png)

Order package:

![Order GHCR package](screenshots/ghcr-order-package.png)

### Both containers running

![Running containers](screenshots/running-containers.png)

### Order to Catalog request in Swagger

![Order to Catalog Swagger request](screenshots/swagger-order-to-catalog.png)

## Questions

**Why does the workflow run Maven before building the Docker image?**

The Dockerfile doesn't compile anything, it just copies `target/*.jar` into the image. So Maven has to build and test the app first to make that JAR. If it didn't, there'd be nothing to copy and the image build would fail. It also means if a test fails, a broken image never gets pushed.

**Why can the deployment repository run the application without source code?**

The images on GHCR already have the built JAR and Java 21 inside them. The compose file just points at those images, so Docker pulls them and runs them. No code, Maven or Dockerfile needed on this side.

**Why does Order use catalog rather than localhost?**

Inside the Order container, localhost means the Order container itself, and nothing is running on 8081 there. Compose puts both containers on the same network and `catalog` is the service name, so Docker resolves it to the Catalog container. That's why compose sets `CATALOG_SERVICE_URL=http://catalog:8081`. My Order app still has the dev profile with localhost in it, but the environment variable overrides that, so the call goes to the catalog container.
