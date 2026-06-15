# Lab 8 – Raft Consensus Algorithm (Distributed Systems)

## Objective

Implement a distributed system using the Raft consensus algorithm and understand leader election, fault tolerance, and quorum requirements.

---

## Date Started

24 March 2026

## Date Completed

24 March 2026

---

## Technologies, Tools, or Software Used

* Docker
* Docker Compose
* Python 3.7
* raftos library
* Custom Docker bridge network

---

## What I Implemented

* Created a 3-node Raft cluster
* Observed leader election
* Simulated leader failure
* Verified automatic leader re-election
* Restarted the failed leader and observed it rejoin as a follower
* Extended the setup to a 5-node cluster
* Tested quorum behaviour by stopping multiple nodes
* Verified that the cluster stopped working when the majority was lost

---

## Steps I Followed

1. Created the project folder.
2. Added the required project files.
3. Configured the Python dependencies.
4. Created the Dockerfile.
5. Configured Docker Compose with static IP addresses.
6. Implemented the Raft node logic.
7. Built and started the cluster.
8. Monitored logs for leader election.
9. Verified running containers.
10. Stopped the leader node.
11. Observed a new leader being elected.
12. Restarted the old leader.
13. Shut down the cluster.
14. Extended the setup to five nodes.
15. Started the new cluster.
16. Tested quorum by stopping nodes.
17. Verified behaviour when the majority was lost.

---

## Project Structure

```text id="1c7d0q"
raft_docker_lab/
├── node.py
├── Dockerfile
├── requirements.txt
└── docker-compose.yml
```

---

## Commands Used

```bash id="gkq2n9"
# Build and start the cluster
docker compose up --build

# View logs
docker logs -f node1
docker logs -f node2
docker logs -f node3

# Check running containers
docker ps

# Simulate node failure
docker stop node1

# Restart a node
docker start node1

# Stop the cluster
docker compose down

# Five-node testing
docker compose up --build
docker stop node4 node5
docker stop node3
```

---

## Problems I Faced

* Dependency version conflicts.
* Container networking configuration.
* Delayed log output from containers.

---

## How I Solved Them

* Updated incompatible dependency versions.
* Used static IP addresses with a custom Docker network.
* Added `flush=True` to print statements for real-time logs.

---

## Testing and Verification

* Verified leader election after cluster startup.
* Observed automatic leader re-election after stopping the leader.
* Confirmed that the old leader rejoined as a follower.
* Tested the five-node cluster.
* Verified that the cluster continued working with a majority.
* Confirmed that no leader was elected after losing the majority.

---

## Results or Output

* Three-node cluster successfully elected a leader.
* Cluster recovered automatically after leader failure.
* Restarted nodes rejoined correctly.
* Five-node cluster tolerated two node failures.
* Cluster stopped functioning after losing the majority.
* Demonstrated the quorum requirement of the Raft algorithm.

---

## Key Learnings

* Raft uses leader election and heartbeats for coordination.
* Followers start a new election when the leader becomes unavailable.
* Majority (quorum) is required for consensus.
* Distributed systems can tolerate limited failures.
* Docker containers are useful for simulating distributed environments.
* Static networking simplifies communication between nodes.

---

## Things to Remember for the Future

* Use `flush=True` for container log output.
* Check dependency compatibility before building images.
* Use static IPs for predictable networking.
* Monitor logs while testing leader elections.
* Test quorum by stopping nodes one at a time.
* A Raft cluster cannot function without a majority of nodes.

---

## Possible Improvements

* Add a distributed key-value store.
* Create a health check endpoint.
* Add a dashboard to display cluster status.
* Test network partition scenarios.
* Automate scaling of Raft nodes.
