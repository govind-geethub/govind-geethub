<div align="center">

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=9370DB&center=true&vCenter=true&width=500&lines=Mathematics+%26+Computing+Engineer;Software+Developer;Go+%26+C%2B%2B+Specialist" alt="Typing SVG" />

<br/>

[![Degree](https://img.shields.io/badge/B.Tech-Mathematics%20%26%20Computing-blueviolet?style=flat-square&logo=academia)](https://www.nitdgp.ac.in/)
[![Institute](https://img.shields.io/badge/NIT-Durgapur-4B0082?style=flat-square)](https://www.nitdgp.ac.in/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/govind-kr1905)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:govind16kr@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/govind-geethub)

</div>

---

<!-- 2. About Section -->
## 🔮 Executive Summary

I am an aspiring **Software Engineer** and **Mathematics & Computing** undergraduate specializing in designing performant backend systems, type-safe database pipelines, and low-level storage engines. Leveraging a deep foundation in analytical logic, mathematical probability, and statistical modeling, I engineer clean, scalable code that optimizes infrastructure efficiency and limits service latency.

*   **Software Development Engineering (SDE):** Proficient in building reliable RESTful endpoints, implementing robust middleware layers, and writing maintainable, production-ready backend code using Go and C++.
*   **Systems & Architecture:** Skilled in low-level page-based storage, B+ Tree indexing, thread-safe memory management (LRU Buffer Pools), and concurrent workflows.
*   **Algorithmic Mastery:** Strong core competency in advanced data structures, complex graph theory, dynamic programming, and quantitative problem-solving paradigms.
*   **Mathematical Precision:** Strong foundation in probabilistic modeling, statistical estimation, and high-level algorithmic logic.

> **Open To:** Software Engineer Intern, Software Development Engineer, and Software Engineer Roles

---

<!-- 3. Tech Stack Section -->
## 🛠️ Technological Arsenal

### Languages
<p align="left">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=cpp,go,c,postgres,redis,sql" /></a>
</p>

### Technologies & Tools
<p align="left">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=docker,git,github,postman,html,css" /></a>
</p>

---

<!-- 4. AI / ML / Quantitative Expertise Section -->
## 📊 Quantitative & Theoretical Domain Expertise

| Domain | Proficiency | Details |
| :--- | :--- | :--- |
| **Data Structures & Algorithms** | Advanced | Complex graph theory, advanced dynamic programming, B+ Trees, low-level optimization |
| **Relational Database Theory** | Enterprise | RDBMS internals, page-based binary serialization, transaction boundaries, isolation levels, index structures |
| **Probability & Statistics** | Academic Core | Random variables & distributions, Maximum Likelihood Estimation, hypothesis testing |
| **Object-Oriented Programming** | Core | Dynamic Allocation, Operator Overloading, Templates, Polymorphism, Inheritance |

---

<!-- 5. Featured Projects Section -->
## 🚀 Production-Grade Deployments

<details>
<summary><b>🔹 Custom Database Storage Engine | Go, Systems Engineering, Data Structures, Concurrency</b></summary>
<br/>

> Low-level, page-based database storage engine engineered in Go with dynamic index operations and concurrent memory management.

### System Specifications
| Property | Metric / Architecture |
| :--- | :--- |
| **Stack** | Go, Systems Engineering, Binary Serialization |
| **Storage Structure** | 4KB Fixed Binary Pages & Little Endian Encoding |
| **Indexing** | Dynamic B+ Tree ($O(\log N)$ point lookups, $O(K)$ leaf range scans) |
| **Memory Buffer** | Thread-safe in-memory LRU Buffer Pool with write-back dirty page tracking |
| **Repository** | [custom-database-engine](https://github.com/govind-geethub/custom-database-engine) |

### Engineering Highlights
*   **Storage & Serialization:** Engineered a low-level, page-based database storage engine in Go using 4KB fixed binary pages and custom Little Endian binary serialization.
*   **B+ Tree Indexing:** Implemented dynamic B+ Tree index operations including $O(\log N)$ point lookups, cascading internal node splits, root promotions, and $O(K)$ leaf range scans via linked-list pointers.
*   **LRU Buffer Management:** Designed a thread-safe, in-memory LRU Buffer Pool with write-back dirty-page tracking, significantly reducing disk I/O system call overhead.
</details>

<details>
<summary><b>🔹 RSS Feed Aggregator | Go, PostgreSQL, SQLC, Goose, REST API</b></summary>
<br/>

> High-throughput concurrent system engineered to scrap cross-platform syndicated content safely and reliably.

### System Specifications
| Property | Metric / Architecture |
| :--- | :--- |
| **Stack** | Go, PostgreSQL, SQLC, Goose, REST API |
| **Concurrency** | Goroutines & Thread-Safe Channels |
| **Schema Ops** | Deterministic Database Migrations via Goose |
| **Type Safety** | 100% Compile-Time Verification via SQLC |
| **Repository** | [go-rss-aggregator](https://github.com/govind-geethub/go-rss-aggregator) |

### Engineering Highlights
*   **Concurrent Scraper Engine:** Engineered a concurrent scraping engine in Go, leveraging goroutines and thread-safe channels to minimize data-fetching latency across 50+ concurrent feed subscriptions.
*   **Type-Safe APIs:** Developed a secure REST API with API-key authentication and PostgreSQL integration, utilizing SQLC for type-safe, optimized database query generation.
*   **Deterministic Schemas:** Managed deterministic database schema evolutions and migrations using Goose, ensuring structural integrity and zero-downtime updates.
</details>

<details>
<summary><b>🔹 Low-Latency URL Shortener | Go, Go-Fiber, Redis, Docker, REST API</b></summary>
<br/>

> Sub-millisecond URL management service designed to enforce internal rate limits and handle heavy volumetric spikes.

### System Specifications
| Property | Metric / Architecture |
| :--- | :--- |
| **Stack** | Go, Go-Fiber, Redis, Docker, REST API |
| **Latency** | Sub-millisecond (<1ms) Link Redirection |
| **Caching** | Redis TTL Expiration & Dynamic Key Management |
| **Security** | Custom Rate-Limiting / Anti-DDoS Middleware |
| **Repository** | [shorten-url-fiber-redis](https://github.com/govind-geethub/shorten-url-fiber-redis) |

### Engineering Highlights
*   **In-Memory Optimization:** Achieved sub-millisecond (<1ms) link redirection by implementing Redis as an in-memory cache to minimize primary database lookups.
*   **Containerization & Memory Management:** Containerized the service with Docker for isolated, reproducible deployment environments, and optimized memory overhead via Redis TTL expiration and dynamic cache-key management.
*   **Security Infrastructure:** Hardened backend security by developing custom rate-limiting middleware in Go-Fiber to mitigate endpoint abuse and DDoS vectors.
</details>

---

<!-- 6. Experience / Leadership Section -->
## 💼 Corporate & Leadership Vectors

### Senior Coordinator
**IEEE Student Branch, NIT Durgapur** | *Jun 2026 — Present*

*   Organized multiple technical seminars and inter-college hackathons, managing end-to-end logistics and driving a cumulative footfall of 1,000+ student participants.

---

<!-- 7. Achievements Section -->
## 🏆 Competitive Technical Achievements

<div align="center">

| Recognition | Details |
| :--- | :--- |
| **Flipkart GRID 8.0** | Semi-Finalist, national-level engineering & software challenge |
| **LeetCode Competitive Arena** | Peak Rating **1737** (Top 12% Globally) \| Solved 400+ problems |
| **CodeChef Competitive Arena** | Peak Rating **1501** (2-Star) \| World Rank 435 (Starters 237), World Rank 840 (Starters 221) |
| **Codeforces Competitive Arena** | Peak Rating **1218** (Pupil) |

</div>

---

<!-- 8. Certifications Section -->
## 📜 Academic Formations

### National Institute of Technology Durgapur
[![Degree](https://img.shields.io/badge/NIT_Durgapur-B.Tech_CGPA_8.45-4B0082?style=for-the-badge)](https://nitdgp.ac.in/)

---

<!-- 9. Coding Profiles Section -->
## 💻 Computational Profiles

<div align="center">

[![LeetCode](https://img.shields.io/badge/LeetCode-Samael__1407-FFA116?style=for-the-badge&logo=LeetCode&logoColor=black)](https://leetcode.com/u/Samael_1407/)
[![CodeChef](https://img.shields.io/badge/CodeChef-samael__1407-5B4636?style=for-the-badge&logo=CodeChef&logoColor=white)](https://www.codechef.com/users/samael_1407)
[![Codeforces](https://img.shields.io/badge/Codeforces-Samael__1407-1F8ACB?style=for-the-badge&logo=Codeforces&logoColor=white)](https://codeforces.com/profile/Samael_1407)

</div>
