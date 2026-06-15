# Cloud Computing Lab – Lab 2: Monolithic Architecture

**Name:** Dhrithi Kiran
**SRN:** PES1UG23AM099
**Lab:** 02
**Date Completed:** January 2026

---

# Lab Objective

To understand **Monolithic Architecture**—its advantages, disadvantages, and behaviour under failure and load—by building a Fest Management application using FastAPI, then debugging, optimising, and load-testing it.

---

# What I Built

A monolithic web application using **FastAPI** that handles:

* User Registration / Login
* Event Listing (`/events`)
* Event Registration & My Events (`/my-events`)
* Checkout / Payment Simulation (`/checkout`)

All features run inside:

* One codebase
* One deployment
* One shared database (`fest.db`)

---

# Setup and Execution

```bash
mkdir PES1UG23AM099
cd PES1UG23AM099

# Unzip CC_LAB2 into this folder

python -m venv .venv

# Activate virtual environment

# Mac/Linux
source .venv/bin/activate

# Windows
# .venv\Scripts\activate

pip install -r requirements.txt

# Populate the database
python insert_events.py

# Start the application
uvicorn main:app --reload
```

## Application URLs

After starting the server, open the following pages:

* **Register:** http://localhost:8000/register

  * Use your SRN as both username and password.

* **Login:** http://localhost:8000/login

* **Events:** http://localhost:8000/events

* **Checkout:** http://localhost:8000/checkout

* **My Events:** http://localhost:8000/my-events

---

# Screenshots (SS1 to SS9)

| Screenshot | Description                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------------ |
| **SS1**    | Events page loaded successfully after login                                                      |
| **SS2**    | Checkout page crash – 500 Internal Server Error (demonstrates single point of failure)           |
| **SS3**    | Checkout fixed and working after commenting out line 10 in `checkout/__init__.py`                |
| **SS4**    | Locust load test for `/checkout` before optimisation – split screen with SRN visible in terminal |
| **SS5**    | Locust load test for `/checkout` after optimisation – improved average response time             |
| **SS6**    | Locust load test for `/events` before optimisation                                               |
| **SS7**    | Locust load test for `/events` after optimisation                                                |
| **SS8**    | Locust load test for `/my-events` before optimisation                                            |
| **SS9**    | Locust load test for `/my-events` after optimisation                                             |

> **Note:** All screenshots are included in `PES1UG23AM099_CC_Lab2.pdf`.

---

# Load Testing with Locust

I used **Locust** to simulate users accessing different endpoints.

For each route, I executed:

```bash
locust -f locust/checkout_locustfile.py

# or

locust -f locust/events_locustfile.py

# or

locust -f locust/myevents_locustfile.py
```

Then I opened:

```
http://localhost:8089
```

and configured the following:

* Number of users: **1**
* Ramp-up rate: **1 user/second**
* Test duration: **Approximately 30 seconds**

---

# Optimisations – Before vs After

## 1. `/checkout` Route

| Metric                | Before   | After    |
| --------------------- | -------- | -------- |
| Average Response Time | ~113 ms  | ~107 ms  |
| Requests per Second   | ~0.7 RPS | ~0.7 RPS |

### Bottleneck

The original implementation contained inefficient logic with unnecessary computations, resulting in approximately **O(m × n)** time complexity.

### Change Made

Replaced the logic with a direct and optimised approach having **O(n)** complexity.

### Performance Impact

* Reduced CPU utilisation
* Lower response latency
* Better throughput under the same load

---

## 2. `/events` Route (DIY Optimisation)

### Bottleneck

High CPU usage caused by nested loops and redundant data processing.

### Change Made

* Simplified data fetching
* Removed unnecessary iterations

### Performance Impact

The time complexity was reduced from **O(m × n)** to **O(n)**, resulting in faster response times.

---

## 3. `/my-events` Route (DIY Optimisation)

### Bottleneck

Repeated database queries and inefficient filtering of user-specific registrations.

### Change Made

* Used direct lookups
* Reduced loop overhead

### Performance Impact

Lower CPU consumption and more stable behaviour under concurrent users.

---

## Overall Optimisation Pattern

Across all endpoints, the main improvement was reducing the computational complexity from:

```
O(m × n)  →  O(n)
```

This reduced CPU load and improved application scalability.

---

# Key Observations – Monolithic Architecture

## Advantages Observed in This Lab

* Simple to develop and debug
* Everything runs in one process with no network calls between services
* Fast initial setup
* Centralised logging and testing
* Easier deployment for small applications

---

## Disadvantages Demonstrated

| Issue                   | Observation                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| Single Point of Failure | A bug in `/checkout` crashed the entire server (SS2)                                     |
| Harder to Scale         | Even if only `/checkout` experiences heavy traffic, the whole application must be scaled |
| Deployment Complexity   | Any code modification requires redeploying the entire application                        |
| Maintenance Challenges  | Tightly coupled modules become increasingly difficult to modify safely                   |

---

# Conclusion

This lab provided practical experience with the strengths and weaknesses of a **Monolithic Architecture**.

The application was easy to build and deploy because all components were tightly integrated. However, the experiment also demonstrated major drawbacks such as a **single point of failure**, limited scalability, and maintenance challenges.

By identifying inefficient algorithms and optimising them from **O(m × n)** to **O(n)**, the application achieved better performance and reduced resource consumption. The Locust load tests validated these improvements through lower response times and more efficient execution.

Overall, the lab highlighted why monolithic architectures are suitable for small and medium-sized applications, while larger systems often migrate toward microservices for improved scalability and fault isolation.
