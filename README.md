# Horizon Demo Spring Boot

Dummy Spring Boot application for validating the Horizon DevOps Pipeline service.

Use this repo with:

- `ProjectType`: `SpringBoot`
- `RepositoryType`: `GitHub`
- `Branch`: `main`

Build commands expected by the pipeline:

- `mvn -B -DskipTests clean package`
- Docker image build from `Dockerfile`

The container exposes port `8080` and provides:

- `/`
- `/health`
