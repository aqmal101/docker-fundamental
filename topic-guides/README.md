# Docker Fundamentals — Topic Guides

This guide summarizes the learning objectives, concepts, commands, exercises, expected outcomes, troubleshooting, and key takeaways for each chapter. The chapter folders remain the primary resource for detailed notes, lab steps, screenshots, and exercise results.

> The outcomes mentioned here are expectations, not a guarantee that all exercises have been executed. Please record your actual results and any discrepancies encountered in your individual lab notes.

## 01 — Introduction to Containers

- **Learning Objectives:** Explain what containers are, why they are useful, and how they differ from virtual machines and host processes.
- **Key Concepts:** Containerization, isolation, portability, host/guest resource use, and examples of container technology.
- **Commands Reference:** No Docker command set is central here; use the lab environment preparation notes before running later Docker commands.
- **Hands-on Practice:** Review container examples, compare a host, VM, and container, and prepare the lab environment ([chapter notes](../1-introduction-to-container/README.md)).
- **Expected vs. Actual Results:** Be able to describe the differences and confirm the lab prerequisites; add environment-specific observations to the lab notes.
- **Troubleshooting:** Check the lab preparation notes for setup and environment issues.
- **Key Takeaways:** Containers package and isolate applications while sharing the host kernel; they are not simply smaller virtual machines.

## 02 — Introduction to Docker

- **Learning Objectives:** Describe Docker's role and components, install or verify Docker, and run a first container.
- **Key Concepts:** Docker Engine, daemon/client, images, containers, Docker Desktop, and the relationship between an image and a running container.
- **Commands Reference:** `docker version`, `docker info`, `docker run`, `docker ps`, and `docker stop` (see the [installation and run labs](../2-introduction-to-docker/)).
- **Hands-on Practice:** Install Docker, then follow the three `docker run` labs to start and inspect containers.
- **Expected vs. Actual Results:** Docker should report a working client/engine and a requested container should start; record platform/version differences and command output in the labs.
- **Troubleshooting:** For daemon, installation, image-pull, or container-start errors, consult the relevant installation/run lab.
- **Key Takeaways:** Docker provides a consistent workflow for obtaining images and creating, running, and managing containers.

## 03 — Managing Docker Containers

- **Learning Objectives:** Manage container lifecycle, images in registries, persistent data, and container networking.
- **Key Concepts:** Container states, registries and tags, volumes and mounts, network drivers, and the difference between container and persistent data lifecycles.
- **Commands Reference:** `docker run`, `ps`, `inspect`, `stop`, `restart`, `rm`, `login`, `pull`, `push`, `volume`, and `network` (see the [chapter index](../3-managing-docker-container/README.md)).
- **Hands-on Practice:** Complete lifecycle, registry, volume, and network exercises, including the mount and network labs.
- **Expected vs. Actual Results:** Containers should transition to the requested state, mounted data should remain available through the intended lifecycle, and connected containers should communicate as configured. Record actual output in each exercise.
- **Troubleshooting:** The chapter README has a categorized index for name/port conflicts, registry authentication and rate limits, volume permissions, and network reachability.
- **Key Takeaways:** Containers are replaceable; use volumes for data that must outlive them, and choose a network and registry workflow intentionally.

## 04 — Creating Custom Docker Images

- **Learning Objectives:** Inspect, tag, and distribute images, then build an image from a Dockerfile.
- **Key Concepts:** Image layers, build context, Dockerfile instructions, tags, registries, and the relationship between an image and a container.
- **Commands Reference:** `docker image ls`, `pull`, `tag`, `push`, `build`, and `docker history` (see the [chapter labs](../4-creating-custom-docker-container-image/)).
- **Hands-on Practice:** Explore images and Dockerfiles, build the Flask example, and complete the Dockerfile review and quiz labs.
- **Expected vs. Actual Results:** A successful build should produce a tagged image that can start the intended application; compare build output and application behavior with each lab's expected result.
- **Troubleshooting:** Check the relevant lab for build-context/path errors, invalid Dockerfile instructions, missing dependencies, and tag or registry issues.
- **Key Takeaways:** A clear Dockerfile and controlled build context make image creation repeatable; tags identify versions but do not themselves guarantee immutability.

## 05 — Docker Compose

- **Learning Objectives:** Define, build, run, and scale a multi-service application declaratively.
- **Key Concepts:** Compose projects and services, YAML configuration, service networking, overrides, image builds, and service scaling.
- **Commands Reference:** `docker compose config`, `up`, `build`, `ps`, `logs`, `scale` (or `up --scale`), and `down` (see the [chapter notes](../5-docker-compose/README.md)).
- **Hands-on Practice:** Run a multi-service app, build its images, deploy and tear it down, and scale a service using the chapter and scaling lab.
- **Expected vs. Actual Results:** Compose should create the declared services and network; scaling should adjust the number of service containers where the application and port configuration allow it. Record the observed output.
- **Troubleshooting:** Validate YAML with `docker compose config`; check service logs, image/build paths, port conflicts, and service dependencies.
- **Key Takeaways:** Compose describes an application as a set of cooperating services and makes common multi-container operations repeatable.

## 06 — Docker Continuous Integration

- **Learning Objectives:** Understand how Docker images fit into CI workflows and how to automate image builds and delivery.
- **Key Concepts:** CI pipeline stages, repeatable builds, Docker Hub automated builds, image tags, registry credentials, and pull/build limits.
- **Commands Reference:** `docker build`, `docker login`, `docker tag`, and `docker push`; use the workflow-specific examples in the [chapter notes](../6-docker-continuous-integration/README.md).
- **Hands-on Practice:** Follow the CI-with-Docker and Docker Hub automated-build exercises.
- **Expected vs. Actual Results:** A configured pipeline should build and publish the intended image after its trigger; record the run status, resulting tag, and any differences in the lab notes.
- **Troubleshooting:** Check build context and Dockerfile paths, registry authentication and permissions, tag naming, and registry usage limits.
- **Key Takeaways:** CI can make image builds consistent and repeatable; protect credentials and avoid unnecessary registry pulls.

## 07 — Docker Swarm and Portainer

- **Learning Objectives:** Create and operate a Swarm, deploy and scale services, and manage Docker resources with Portainer.
- **Key Concepts:** Swarm manager/worker nodes, services, replicas, rolling updates, overlay networking, and Portainer's management interface.
- **Commands Reference:** `docker swarm init`, `docker swarm join`, `docker node ls`, `docker service create`, `docker service ls`, `docker service scale`, and `docker service update` (see the [chapter labs](../7-docker-swarm-&-container/)).
- **Hands-on Practice:** Create a Swarm, deploy/update/scale a service, install and configure Portainer, and run/build/push an image through Portainer.
- **Expected vs. Actual Results:** Nodes should join the cluster and service replicas should converge to the requested count; record node status, task state, and Portainer observations.
- **Troubleshooting:** Verify node reachability and join tokens, required Swarm ports, service task errors, image availability, and Portainer endpoint configuration.
- **Key Takeaways:** Swarm schedules services across nodes while Portainer offers a UI for management; verify service state rather than relying only on a successful command response.

## 08 — Logging Driver

- **Learning Objectives:** Understand how Docker routes container logs and select/configure a logging driver for a use case.
- **Key Concepts:** Container stdout/stderr, logging drivers, local versus remote log destinations, driver options, and log retention.
- **Commands Reference:** `docker info`, `docker inspect`, `docker logs`, and `docker run --log-driver ...` (see the [chapter notes](../8-logging-driver/README.md) and logging-driver lab).
- **Hands-on Practice:** Configure a logging driver and inspect where and how container output is collected.
- **Expected vs. Actual Results:** Container output should be available through the selected driver or destination as supported; record driver settings and observed logs.
- **Troubleshooting:** Check whether the chosen driver supports `docker logs`, validate driver options and daemon configuration, and inspect connectivity to remote log services.
- **Key Takeaways:** Logging is a runtime configuration choice; plan retention and collection so logs are useful without exhausting host storage.

## 09 — Health Check

- **Learning Objectives:** Define and inspect a health check that tests application readiness rather than merely process existence.
- **Key Concepts:** `starting`, `healthy`, and `unhealthy` states, probe interval/timeout/retries, and the distinction between health status and container restart policy.
- **Commands Reference:** `docker inspect`, `docker ps`, and Dockerfile `HEALTHCHECK` or Compose `healthcheck` (see the [chapter notes](../9-docker-health/README.md) and lab).
- **Hands-on Practice:** Add or configure a health check, observe successful and failing probes, and inspect the resulting container state.
- **Expected vs. Actual Results:** A passing probe should report healthy; repeated failures should report unhealthy after configured thresholds. Note that Docker health status alone does not automatically restart a container.
- **Troubleshooting:** Ensure the probe tool exists inside the image, the endpoint is reachable from inside the container, and timeout/interval values suit startup behavior.
- **Key Takeaways:** A meaningful health check tests the service's ability to do useful work and supports monitoring and orchestration decisions.

## 10 — Docker Security

- **Learning Objectives:** Identify Docker's security boundaries and apply safer container, daemon, and secret-handling practices.
- **Key Concepts:** Namespaces and cgroups, daemon attack surface, least privilege, Linux capabilities, seccomp, CIS Docker Benchmark, and secrets.
- **Commands Reference:** `docker inspect`, `docker run --user`, `--read-only`, `--cap-drop`, and `docker secret` in Swarm where applicable (see the [security chapter](../10-security/README.md) and labs).
- **Hands-on Practice:** Review benchmark guidance, examine secure-computing-mode behavior, and complete the security and secret-management labs.
- **Expected vs. Actual Results:** Restricted settings should reduce container privileges while allowing the intended workload; record each test's observed behavior and any blocked operations.
- **Troubleshooting:** When a workload fails under restrictions, inspect permissions, capabilities, seccomp denials, mount modes, and secret scope; do not remove controls without understanding the cause.
- **Key Takeaways:** Container isolation is not a substitute for host security; use least privilege, keep the daemon protected, and avoid embedding secrets in images.

## 11 — Storage Driver

- **Learning Objectives:** Explain how Docker stores image layers and container changes, and identify when to use a storage driver versus a volume.
- **Key Concepts:** Copy-on-write layers, image read-only layers, container writable layer, storage-driver configuration, and persistent volumes.
- **Commands Reference:** `docker info`, `docker image inspect`, `docker inspect`, and `docker volume` (see the [storage chapter](../11-storage-driver/README.md)).
- **Hands-on Practice:** Inspect the active storage driver and complete the configuration and storage-driver exercises.
- **Expected vs. Actual Results:** The engine should report its active storage driver and writable-layer changes should be container-scoped; verify persistence separately using a volume.
- **Troubleshooting:** Check driver support and daemon configuration before changing drivers; back up data and follow the chapter's configuration notes because changing drivers can affect local images/containers.
- **Key Takeaways:** A container writable layer is ephemeral and not ideal for write-heavy persistent data; volumes are generally the right persistence mechanism.

## 12 — Logging and Error Handling

- **Learning Objectives:** Inspect container output, limit log growth, and diagnose startup, process-exit, and health-check failures.
- **Key Concepts:** stdout/stderr, logging drivers and rotation, PID 1 and signal handling, exit codes, restart policies, and health checks.
- **Commands Reference:** `docker logs`, `docker inspect`, `docker events`, and `docker compose logs` (see the [chapter notes](../12-logging-and-error-handling/README.md) and log-check exercise).
- **Hands-on Practice:** Generate and inspect logs, check container status and exit information, and test the chapter's error-handling examples.
- **Expected vs. Actual Results:** Logs should expose application output and failure context; configured rotation should bound retained logs. Record actual outputs and distinguish a process failure from an unhealthy probe.
- **Troubleshooting:** Check the application writes to stdout/stderr, inspect exit/OOM state and health status, validate entrypoint behavior, and avoid uncontrolled restart loops.
- **Key Takeaways:** Reliable diagnosis needs observable logs, deliberate retention, and clear process/health semantics—not just automatic restarts.

## 13 — Lab Challenge

- **Learning Objectives:** Apply Docker skills to deploy a multi-container HAProxy setup and a Laravel application.
- **Key Concepts:** Reverse proxying, service/container networking, application dependencies, image builds, Compose configuration, and deployment validation.
- **Commands Reference:** Use the commands documented in each challenge; common workflows include `docker compose config`, `build`, `up`, `ps`, `logs`, and `down`.
- **Hands-on Practice:** Complete [Challenge 1: HAProxy](../13-lab-challenge/13.1-challenge-1-haproxy-with-docker/) and [Challenge 2: Laravel](../13-lab-challenge/13.2-challenge-2-deploy-laravel-with-docker/).
- **Expected vs. Actual Results:** HAProxy should route requests to configured backends and the Laravel app should become reachable with its required services. Record test requests, status codes, and any differences from the challenge instructions.
- **Troubleshooting:** Check Compose configuration, container logs, service names and network membership, port bindings, application dependencies, and HAProxy upstream configuration.
- **Key Takeaways:** A deployment works only when images, configuration, networking, dependencies, and validation are considered together; document actual test results for each challenge.
