# DevOps_Research
Noted about sth of research from DevOps and knowledge should know
Knowledge
-------------
Cloudflare: public face of reach site over internet as DNS, CDN, WAF, Access / zero trust ..
Benefits:
No inbound firewall holes
Home IP stays hidden
Cloudflare remains the only public entry point
Cloudflare Tunnel (important security choice)
Instead of opening ports like 80/443 on the home router, a tunnel agent inside the homelab makes an outbound HTTPS connection to Cloudflare.
Homelab Boundary: Inside the dashed Homelab Boundary, the tunnel lands on a Gateway VM running Nginx
Gateway VM (Nginx) / Homelab gateway (Nginx VM)
 Traffic from Cloudflare arrives already decrypted (from Cloudflare’s perspective) and continues as HTTP internally
Noted: So Nginx is not terminating certificates; it is just proxying internal HTTP traffic into the cluster
It acts as an internal reverse proxy and can add:
Security headers
Optional rate limiting
First routing hop before Kubernetes
Kubernetes Ingress (K3s + Traefik): Next hop is K3s Ingress (Traefik) — the cluster entrypoint and (k3s) it a lightweight Kubernetes distribution, common for homelabs
Responsibilities:
Host / path-based routing: e.g. tfdevs.com → website, api.tfdevs.com → API, /assets → static
Load balancing across pod replicas
SSL passthrough only if needed (normally not, since TLS already ended at Cloudflare)
Appication Service (pods): Traefik routes to three service groups, each with replicas:
 Website - NuxtJS
Main website
SSR = Server-Side Rendering (HTML built on the server per request)
Good for SEO and dynamic pages
API Service
Backend APIs for data/business logic
Separate from the website pods so it can scale independently
Static / Asset Service - Nginx
Images, CSS, JS bundles, downloads, etc.
Served by Nginx pods for efficiency
Supporting infrastructure (data & ops): App pods talk inward to
DB : Primary database
Redis : Cache and sessions
S3 : Object/file storage
RabbitMQ : Async jobs / messaging
Prometheus / Grafana : Metrics, dashboards, logs
summary
Users hit Cloudflare over HTTPS; Cloudflare securely tunnels into a private homelab; Nginx and Traefik route HTTP traffic to Nuxt, API, and static pods, which use Postgres/Redis/storage/queues behind them
User → Internet → Cloudflare → Cloudflare Tunnel → Nginx Gateway VM → K3s Ingress (Traefik) → Services (Nuxt / API / Static)

*-------------*

Business Analyst (BA) & Technical Business Analyst (Technical BA)
Business Analyst BA
Requirement gathering
Stakeholder communication
Business process analysis
User stories & documentation
Gap analysis (current vs target state)
Business rules & workflows
UAT coordination
Improving business outcomes
Technical Business Analyst
API understanding
System integrations
Database concepts
Technical workflows
Data mapping
Functional + technical analysis
Close work with architects & developers
Translating business needs into technical specs

*-------------*

Arround Step
Development cycle
CI/CD 
Linux
Container
Monitor
Script language
version control

*-------------*

Server virtualization
 is a technology that allows one physical server to run multiple virtual servers, called Virtual Machines
physical server 
is a real, physical computer designed to provide services, store data, and run applications for other computers over a network
physical computer
 is a real computer that you can touch, see, and use. It has actual hardware components, such as a CPU, RAM, storage, and a motherboard

*-------------*

DevOps big step*
Step 1
Development process
Step 2
Cloud Provider -> Docker (containerization) yok server toch toch to add in k8s -> K8s -> Terraform (IAC it help for rebuild instant or service if it down) -> Ansible (configuration Management it config machine nimuy nimuy because pc nimuy nimuy have different config) 
Step 3
reduce long time with write script for automate and write script the process for keep to help development and operation oy vea smooth and connect each other jit jit tov
kan ter klang kan ter write script for automation kan jren

4 Main Stage*
Plan: Define requirements, stories, architecture, priorities ( Decide what to build)
Build: Write code, version it, package it (often with containers)(Create a working artifact)
DEPLOY: Release to test/staging/production automatically (Deliver safely and repeatedly)
OPERATE: Run, monitor, fix issues, support users (Keep the system healthy)
flow
PLAN → BUILD → (CI/Test) → DEPLOY → OPERATE
  ↑                                         |
  └────────── Continuous Feedback ──────────┘

*-------------*

11 Step
  [01 Linux] -->[02 Git] -->[03 Docker] -->[04 CI/CD] -->[05 Cloud VM]-->[06 Kubernetes]-->[07 Terraform]-->[08 Ansible] -->[09 SonarQube] -->[10 Trivy]-->[11 Prometheus + Grafana]

*-------------*

IoT (Internet of Things) means connecting everyday physical devices to the internet so they can collect data, share it, and sometimes act automatically.
Device/Sensor → Network (Wi‑Fi/4G/5G/LoRa) → Cloud/Server → App/Dashboard → Action/Alert

IoT devices (sensors, smart devices, etc.)

*-------------*

	Apache Kafka     	                            RabbitMQ
Model Distributed log (append to partitions)      Message broker (exchange → queues)
Produce  Append to a partition                           Publish to an exchange
Consume Poll (consumers pull)                            Push (broker pushes)
Tracking Offsets per partition                              Queue delivery / ack
Best at High-throughput event streams, replay   Flexible routing, task queues

*-------------*
1. Reverse Proxy
A server that accepts client requests on behalf of backend servers.
2. API Gateway
A specialized entry point for APIs, especially in microservice architectures.
3. Load Balancer
A distributor that spreads requests across multiple servers so no single server is overloaded.

*-------------*
Cloud computing means using computing resources (servers, storage, databases, networks, software) over the internet instead of buying and running all that hardware yourself.

*-------------*

==> Udemy Research <==

DevOps life cycle is usually pictured as a loop:
Plan — decide what to build.
Code — write it.
Build — compile or package it.
Test — check that it works.
Release — make it ready to ship.
Deploy — put it on servers.
Operate — keep it running.
Monitor — watch for problems, then feed what you learn back into planning.

NOTED: Daily role. A DevOps spends the day wiring that loop: writing pipelines, fixing broken builds, deploying services, watching logs and alerts, and making environments repeatable so a new server or a new environment can be created the same way every time.
DevOps turns that into a continuous loop; CI/CD automates the loop; Docker, Terraform, and Kubernetes are the tools that package the app, build the infrastructure, and run it at scale.

NOTE: 
 Developers want to ship new features. Operations wants the system to stay stable. When those groups work apart, code sits waiting: built on one machine, tested late, and deployed by hand. DevOps engineers connect the two so a change moves from idea to production in a repeatable way.
What they automate. They turn the delivery steps into scripts and pipelines instead of manual work:
Planning — tie work items to branches and releases so everyone sees what is shipping.
Building — compile and package the app the same way every time (often with Docker).
Testing — run tests automatically on every change, so broken code is caught before it reaches users.
Deploying — push a passing build to test or production without someone clicking through servers.

*-------------*

Overall Knowledge
1. Know basic of coding relate with setup and config env of compile code
2. Know about automation as tool (ansible, pipeline) or part with delivery of development into server
3. Know about the concern of server as Linux and Window
4. Know about the Security
5. Know about the Monitor relate with log

*-------------*

Bash Script: is a file of Linux commands that runs automatically.
Build and deploy an application, such as compiling code, building a Docker image, and pushing it.
Set up a server, such as installing packages, creating folders, and setting environment variables.
Run in CI/CD, such as the steps in Jenkins or GitLab CI: test, build, then deploy.
Automate checks, such as health checks, backups, and cleanup.

*-------------*
Nginx : is a web server and revers proxy,  It receives requests from browsers or other clients and decides how to handle them: serve a file, pass the request to an application, or send it to another server

Always use
Serve websites — deliver HTML, CSS, JavaScript, and images.
Act as a reverse proxy — sit in front of apps (Node, Python, Java, and others) and forward traffic to them.
Balance load — spread requests across several servers so no single one is overloaded.
Terminate HTTPS — handle SSL/TLS certificates so traffic is encrypted.
Cache and compress — speed up responses and reduce bandwidth.

*-------------*

SonarQube is a tool that automatically checks your source code in the CI/CD pipeline. It looks for bugs, security problems, weak code quality, and how much of the code is covered by tests. The team uses it to keep one consistent standard before code goes to production

*-------------*
end-to-end DevSecOps pipeline

1. Checkout the private git repo
2. Build and test (CI)
3. Run SCA and generate and SBOM
4. SonarQube analysis
5. Package and containerize
6. Push the image and SBOM to the rie
7. Deploy to staging
8. Run DAST and smoke tests
9. Promote to production
10. Continuous monitoring
