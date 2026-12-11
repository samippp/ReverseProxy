# Kubernetes plan

## Goal

Run the gateway and its backends in a local Kubernetes cluster. The gateway's own balancer keeps up with backend pods as they come and go, and the backends autoscale on the load the gateway sees. Scaling and rollouts happen under load with **0 failed requests**.

k8s runs and scales the backends. Your gateway still decides where each request goes.

**Results to show in the README:** a rollout under load with 0 errors (before vs after), how quickly new pods get traffic, and the replica count following a load ramp.

---

## Phase 0: Run it in a cluster

**Objective:** the gateway, backends and Postgres all run in `kind`, and you can load test the gateway from your machine.

**Done when:** `load-test.sh` succeeds against the cluster.

**Questions**
- How does the gateway get its config and secrets when there's no `.env` file?
- Where does the database schema come from in a fresh cluster?
- The gateway points at the backend *Service* for now. How many backends does your balancer think it has, and who is actually spreading the load?
- Does one backend pod ever run out of capacity in a load test? If not, what would autoscaling have to react to?

## Phase 1: Discover backends live

**Objective:** the balancer's backend list follows the pods that k8s says are ready, while running, with no restart.

**Done when:** scaling the backends to 6 spreads traffic over all 6, and scaling back down stops traffic to the removed pods.

**Questions**
- Which k8s API tells you the current pod IPs behind a Service, and how do you get told about changes instead of polling?
- A pod is ejected by your health checks, then the pod list changes. Should it still be ejected? What about its backoff history?
- What should happen if there are zero pods?
- Can `Next()` still be lock-free when the list changes underneath it? Which reads in the balancer assume the list never changes?
- What permissions does the gateway need to read the API?
- Should local dev (`dev-up.sh`) and the tests keep working without a cluster?

## Phase 2: Zero-error rollouts

**Objective:** replacing every backend pod under load causes no failed requests.

**Done when:** you have the error count before your changes, and 0 after, and you can repeat the result.

**Questions**
- When a pod is told to stop, what happens to requests in progress? To new requests already on their way?
- How long does it take for "this pod is terminating" to reach your gateway, and what does the pod do in that time?
- How does k8s know a new pod is ready for traffic?
- Which failures do your existing health checks and retries already cover, and which do they miss? (Try force-deleting a pod.)
- Could the gateway itself be updated without errors?

## Phase 3: Autoscale on request rate

**Objective:** the number of backend pods follows the request rate, measured by the gateway.

**Done when:** a load ramp up and down shows replicas following the load, with no errors, and there's a graph in the README.

**Questions**
- What should the gateway measure, and how do you expose it without slowing down the hot path? (Compare against your benchmarks.)
- How does a number on the *gateway* drive the scaling of *other* pods?
- How much can one pod handle, and what target should the autoscaler aim for?
- How do you stop it from scaling up and down too quickly in a row?
- Does scaling on request rate react better than scaling on CPU? Measure both.

---

**Out of scope:** multiple gateway replicas, NetworkPolicy, operators, Helm for our own manifests, service mesh.

**After each phase:** update `CLAUDE.md` and run `go test -race ./proxy/ ./tests/`.

