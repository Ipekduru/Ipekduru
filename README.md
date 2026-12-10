```console
ipek@sakarya:~$ kubectl describe engineer ipek-duru
Name:         İpek Duru
Namespace:    computer-engineering   # Sakarya University, 2023–2027
Status:       Running (4th year)
Targets:      devops, sre, middleware, networking, network-security
Current Work: FWLens (firewall analysis), SDN enterprise network lab
```

```console
ipek@sakarya:~$ git log --oneline career
a3f9c21 (HEAD) Intertech – DenizBank · Infrastructure & Systems Engineering Intern · Aug–Sep 2026
               rotated through Cloud Platforms, Middleware, Active Directory, Digital Workplace
               deployed services on Kubernetes (Kind), monitored with Prometheus + Grafana
               built an Active Directory lab: Domain Controller, OU, GPO
7b2e0d4        Inventiv – Multinet · Software Engineering Intern · Jul–Aug 2026
               FX rate aggregation with ASP.NET Core, C#, Apache Kafka
               worked on CI/CD and production releases
```

```console
ipek@sakarya:~$ nmap -sV ipek-duru
PORT     STATE  SERVICE          VERSION
22/tcp   open   infrastructure   Docker, Kubernetes, Helm, Linux, VMware ESXi, Active Directory
443/tcp  open   cloud-devops     Azure, Azure DevOps, CI/CD, Git, Prometheus, Grafana
53/udp   open   networking       TCP/IP, DNS, HTTP/REST, OSI model, routing
9092/tcp open   middleware       Apache Kafka, RabbitMQ
8080/tcp open   languages        Python, C#, SQL, Bash, ASP.NET Core, Django
```

#### `$ kubectl get projects`

| NAME | STATUS | WHAT IT DOES | STACK |
|---|---|---|---|
| [k8s-monitoring-lab](https://github.com/Ipekduru/intertech-kubernetes-lab) | `Running` | Two .NET microservices on a Kind cluster, monitored with Prometheus & Grafana | Docker · Kind · Helm · Prometheus · Grafana |
| fwlens | `Building` | Checks firewall configs against CIS benchmarks, finds broad rules and rule shadowing, explains findings with an LLM | Python |
| sdn-enterprise-net | `Building` | Enterprise network in Mininet: OpenFlow routing, load balancing, link failover | Mininet · OpenFlow · POX |
| [online-learning-platform](https://github.com/online-courses-grup8/Backend) | `Completed` | 4-person Scrum project; REST backend, Docker, Azure DevOps CI/CD (build, test, deploy) | Django · PostgreSQL · Docker · Azure |
| [fx-rate-aggregator](https://github.com/Ipekduru/fx-rate-aggregator) | `Completed` | Real-time FX rate aggregation and cross-rate calculation | .NET · Apache Kafka |

#### `$ curl -s contact`

→ [linkedin.com/in/ipekkdruu](https://www.linkedin.com/in/ipekkdruu/)
