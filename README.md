<div align="center">

<img width="100%" alt="Sudhanshu Kumar, Java Backend Developer" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:2c5364,100:7f5af0&height=210&section=header&text=Sudhanshu%20Kumar&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Java%20Backend%20Developer&descSize=20&descAlignY=58" />

<a href="https://github.com/ATSudhanshuKumar">
  <img alt="Java 21 and Spring Boot. Event-driven microservices. Build. Break. Debug. Repeat." src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=7F5AF0&center=true&vCenter=true&width=600&lines=Java+21+and+Spring+Boot;Event-driven+microservices;Build.+Break.+Debug.+Repeat." />
</a>

</div>

## 👋 About me

I'm a backend developer working on a Java 21 and Spring Boot microservices platform that runs on Kubernetes. Most of my work is REST APIs, database design and migrations, and admin and reporting features.

<!-- Fill these in, then move them out of this comment so they show up:
- 🌱 I'm currently learning **TOPIC**
- 💬 Ask me about **TOPIC**
- ⚡ Fun fact: **FACT**
-->

## 🚀 What I work on

| Area | What I build |
|---|---|
| **Catalog and content** | APIs for in-app content in English and Hindi, media uploads, and app configuration |
| **Wallet and payments** | Purchase breakdowns, bonus reports, transaction feeds, and failed-payment exports |
| **Invoicing** | Branded PDF tax invoices and their download flow |
| **Admin and analytics** | Admin user management, active-user reports, and AI usage insights |
| **Shared libraries** | Common error handling and safer HTTP request logging |

## 🏗️ The kind of system I work in

A simplified view of the architecture. Slow work moves to a queue so that API calls stay fast.

```mermaid
flowchart TB
    clients["Mobile app, website, admin console"]
    lb["Load balancer"]
    auth["Keycloak<br/>OAuth2 and JWT"]

    subgraph k8s["Kubernetes"]
        api["REST services<br/>Java 21, Spring Boot"]
        workers["Queue consumers<br/>scaled by queue depth"]
        ai["AI services"]
    end

    mq[["RabbitMQ"]]

    subgraph data["Data stores"]
        pg[("PostgreSQL")]
        mongo[("MongoDB")]
        redis[("Redis")]
    end

    clients -->|HTTPS| lb
    lb --> api
    clients -.->|sign in| auth
    api -.->|validate token| auth
    api -->|publish event| mq
    mq -->|consume| workers
    api --> ai
    api --> data
    workers --> data
```

## 🔄 How code reaches production

Deployments follow GitOps: Git holds the desired state, and the cluster is synced to match it.

```mermaid
flowchart LR
    dev["Merge code"] --> ci["GitHub Actions<br/>build image"]
    ci -->|push| reg[("Image registry")]
    ci -->|update image tag| git["Manifests repo<br/>Helm charts"]
    git -->|detect change| argo["Argo CD"]
    argo -->|sync| cluster["Kubernetes"]
    reg -->|pull image| cluster
    cluster -->|metrics, logs, traces| obs["Grafana"]
    obs -.->|find and fix| dev
```

## 🛠️ Tech stack

<div align="center">

<!-- Add or remove names in the list after "i=". All icon names: https://skillicons.dev -->

**Backend and data**

<img alt="Java, Spring, Hibernate, Maven, PostgreSQL, MongoDB, Redis, RabbitMQ" src="https://skillicons.dev/icons?i=java,spring,hibernate,maven,postgres,mongodb,redis,rabbitmq&theme=dark" />

**Platform my services run on**

<img alt="Docker, Kubernetes, AWS, GitHub Actions, Prometheus, Grafana" src="https://skillicons.dev/icons?i=docker,kubernetes,aws,githubactions,prometheus,grafana&theme=dark" />

**Everyday tools**

<img alt="IntelliJ IDEA, VS Code, Postman, Git, GitHub" src="https://skillicons.dev/icons?i=idea,vscode,postman,git,github&theme=dark" />

</div>

## 📈 GitHub streak

<div align="center">

<img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=ATSudhanshuKumar&theme=tokyonight&hide_border=true" />

</div>

<!-- Replace YOUR-LINKEDIN, then move this section out of the comment:
## 🤝 Let's connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/YOUR-LINKEDIN)

</div>
-->

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:7f5af0,50:2c5364,100:0f2027&height=110&section=footer" />
