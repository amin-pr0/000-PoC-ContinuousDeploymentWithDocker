# 000-PoC-ContinuousDeploymentWithDocker

## Explanation of configuration files

**The file `haproxy.cfg` :**

This configuration sets HAProxy to HTTP mode so it can inspect the incoming API requests from the Docker client. It looks for a header named X-Target-VM and routes the traffic to the corresponding backend.

**The file `docker-compose.yml` :**

This file connects the simulated VMs, the load balancer, and the client. Notice that the Docker version is explicitly set to 27.1 to ensure support for the experimental `DOCKER_CUSTOM_HEADERS` environment variable.


## How to Run and Verify the PoC

Follow these steps to spin up the environment and prove that the routing works.

**Step 1: Start the environment**

Open a terminal in the directory containing the files and run:

```bash
docker compose up -d
```

**Step 2: Access the client container**

Execute commands from inside the `client` container to simulate the CI/CD pipeline.

```bash
docker compose exec client sh
```

**Step 3: Target VM 1**

Inside the client container's shell, point the Docker host to HAProxy, and set the custom header using the required `name=value` format:

```bash
export DOCKER_HOST="tcp://haproxy:2375"
export DOCKER_CUSTOM_HEADERS="X-Target-VM=vm1"
```

Now, run a `docker info` command and filter for the node name:

```bash
docker info | grep "Name:"
```

*Verification:* The result should be `Name: vm1-daemon`.

**Step 4: Target VM 2**

Change the header to target the second VM:

```bash
export DOCKER_CUSTOM_HEADERS="X-Target-VM=vm2"
docker info | grep "Name:"
```

*Verification:* The result should be `Name: vm2-daemon`.

**Step 5: Check HAProxy Logs (Optional)**

In order to see the HTTP routing happening under the hood, open a new terminal on the host machine (outside the client shell) and check the HAProxy logs:

```bash
docker compose logs haproxy
```

*Verification:* Because `option httplog` is enabled  in `haproxy.cfg`, it will show exactly which backend (`dind_vm1` or `dind_vm2`) handled each API call.

---

*In the CI/CD environment, it is possible to put the variable at the beginning of a command or use aliases like this :*

```bash
alias docker-vm1='DOCKER_CUSTOM_HEADERS="X-Target-VM=vm1" docker'
docker-vm1 ps
```