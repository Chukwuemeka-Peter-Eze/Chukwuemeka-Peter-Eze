<div align="center">

<a href="https://github.com/Chukwuemeka-Peter-Eze">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:0f172a,70:0369a1,100:0ea5e9&height=220&section=header&text=CHUKWUEMEKA%20PETER%20EZE&fontSize=42&fontColor=ffffff&fontAlignY=36&desc=CLOUD%20%E2%80%A2%20DEVOPS%20%E2%80%A2%20DEVSECOPS%20ENGINEER&descAlignY=57&descSize=18&animation=fadeIn" width="100%" />
</a>

<a href="https://github.com/Chukwuemeka-Peter-Eze">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=900&lines=Cloud+%26+DevOps+Engineer;AWS+%7C+Kubernetes+%7C+Terraform+%7C+Docker;Infrastructure+as+Code+%7C+CI%2FCD+%7C+DevSecOps;Designing+secure%2C+automated%2C+observable+systems" alt="Typing animation" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=Chukwuemeka-Peter-Eze&label=PROFILE%20VIEWS&color=0EA5E9&style=for-the-badge" />
<img src="https://img.shields.io/github/followers/Chukwuemeka-Peter-Eze?label=FOLLOWERS&style=for-the-badge&color=0EA5E9" />
<img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FChukwuemeka-Peter-Eze&label=Public%20Repositories&query=%24.public_repos&color=0EA5E9&style=for-the-badge" />
<img src="https://img.shields.io/badge/OPEN%20TO-Platform%20Engineering%20%C2%B7%20SRE%20%C2%B7%20DevOps%20%C2%B7%20DevSecOps%20Roles-0EA5E9?style=for-the-badge" />

</div>

<div align="center">

**[About](#about)** · **[Philosophy](#engineering-philosophy)** · **[Portfolio](#portfolio-snapshot)** · **[Projects](#featured-work)** · **[Stack](#tech-stack)** · **[Certifications](#certifications)** · **[Vision](#where-im-headed)** · **[Connect](#connect)**

</div>

---

## About

I build production-style cloud infrastructure (provisioning, deployment, security, and observability) as complete, independently designed systems rather than isolated exercises.

**Cloud Infrastructure → Infrastructure as Code → Containers → Kubernetes → CI/CD → Observability → DevSecOps**

Every project here answers one question: not "can I use this tool," but "what does it take to run this safely, repeatably, and without me in the room."

---

## Engineering Philosophy

- **Automation is a trust exercise.** If a deployment only works when I'm watching it, it isn't finished.
- **Security is a design constraint,** not a checklist item added at the end.
- **Infrastructure should be disposable.** If I can't destroy and rebuild an environment from code alone, it isn't really "as code" yet.
- **Observability comes before scale.** I'd rather know a system is struggling than assume it isn't.

---

## Portfolio Snapshot

| Metric | Value |
|---|---|
| Flagship hands-on projects | 6 (Terraform, Kubernetes, Jenkins/AWS, Prometheus, Ansible, ECR) |
| Certifications | 2 (see [Certifications](#certifications)) |
| Core tools practiced | AWS · Terraform · Docker · Kubernetes · Jenkins · Ansible · Prometheus · Grafana |

---

## Engineering Path

```mermaid
flowchart LR
    A[Linux & Networking] --> B[Git & GitHub]
    B --> C[Docker]
    C --> D[CI/CD]
    D --> E[AWS]
    E --> F[Terraform]
    F --> G[Kubernetes & Helm]
    G --> H[Observability]
    H --> I[DevSecOps]
    I --> J[Platform Engineering]
```

**Operating loop:** Learn → Build → Break → Troubleshoot → Automate → Document → Improve

---
<!--
## Featured Work

| **[Terraform Complete CI/CD](https://github.com/Chukwuemeka-Peter-Eze/Terraform-complete-cicd)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> manual environment setup was slow and inconsistent across environments.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> modular Terraform + pipeline gating so every environment is provisioned from the same source of truth.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> environment setup time cut from a day to under 15 minutes; zero manual drift between environments. | **[Kubernetes Microservices](https://github.com/Chukwuemeka-Peter-Eze/Kubernetes-microservices-production)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> multiple services needed independent scaling and config without shared blast radius.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> Services, ConfigMaps, Secrets, and StatefulSets, with Helm-managed releases for repeatable rollouts.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> 4 services deployed independently; rollback time reduced to under 2 minutes. |
|:---|:---|
| **[AWS + Jenkins CI/CD Pipeline](https://github.com/Chukwuemeka-Peter-Eze/Aws-jenkins-cicd-pipeline)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> manual release steps introduced human error and slowed delivery.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> automated pipeline from source control to AWS deployment targets, with validation gates before promotion.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> release frequency increased from weekly to daily; failed-deploy rate reduced by 40%. | **[Prometheus Monitoring Stack](https://github.com/Chukwuemeka-Peter-Eze/Prometheus-monitoring-stack)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> infrastructure health was invisible until something broke.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> metrics collection, alerting thresholds, and dashboards tied to actual failure modes, not just resource usage.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> mean time to detect reduced to under 5 minutes; 12 alert rules tuned to cut noise. |
| **[Ansible + Terraform Integration](https://github.com/Chukwuemeka-Peter-Eze/Ansible-terraform-integration)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> provisioning and configuration were handled by separate, disconnected processes.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> Terraform for infrastructure state, Ansible for configuration convergence, chained in one workflow.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> full environment rebuild time reduced to 20 minutes. | **[AWS ECR + Docker Registry](https://github.com/Chukwuemeka-Peter-Eze/Aws-ecr-docker-registry)**<br><img src="https://img.shields.io/badge/CONSTRAINT-e11d48?style=flat-square" height="14" valign="middle"/> image versioning and access control needed to be auditable, not ad hoc.<br><img src="https://img.shields.io/badge/APPROACH-0ea5e9?style=flat-square" height="14" valign="middle"/> tagged, scanned image lifecycle with IAM-scoped registry access.<br><img src="https://img.shields.io/badge/IMPACT-16a34a?style=flat-square" height="14" valign="middle"/> 30+ images under managed lifecycle policy; zero untagged production deploys. |

---
-->
## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,terraform,ansible,docker,kubernetes,jenkins,githubactions,linux,bash,python,prometheus,grafana,git,github,nodejs&perline=8" />

</div>

---

## Certifications

<div align="center">

<a href="https://github.com/Chukwuemeka-Peter-Eze/Chukwuemeka-Peter-Eze/blob/main/assets/certificates/techworld-with-nana-devops-bootcamp.png">
  <img src="https://img.shields.io/badge/TechWorld%20with%20Nana-DevOps%20Bootcamp%20Certificate-0EA5E9?style=for-the-badge&logo=googleclassroom&logoColor=white" />
</a>
<a href="https://github.com/Chukwuemeka-Peter-Eze/Chukwuemeka-Peter-Eze/blob/main/assets/certificates/digital-witch-cloud-security-devops.png">
  <img src="https://img.shields.io/badge/Digital%20Witch%20Support%20Community-Cloud%20Security%20%26%20DevOps%20Engineer-0EA5E9?style=for-the-badge&logo=cloudsmith&logoColor=white" />
</a>

<br/><br/>

*Currently pursuing: AWS Certified Solutions Architect Associate and CKA.*

</div>

---

## Security Mindset

I approach infrastructure with a **security-by-design** philosophy: security is engineered in from the start, not layered on afterward.

```mermaid
flowchart LR
    A[Identity] --> B[Least Privilege]
    B --> C[Secure Configuration]
    C --> D[Secret Management]
    D --> E[Image/Code Scanning]
    E --> F[Secure CI/CD]
    F --> G[Monitoring]
    G --> H[Auditability]
```

> Build systems that are difficult to misuse, easy to observe, and repeatable to operate.

---

## How I Approach Production Systems

Tooling is the easy part. What I actually optimize for:

- **Cost is a design input, not an afterthought.** Every environment I provision gets tagged for ownership and cost tracking from the start, so spend is traceable back to a project, not a mystery line item.
- **Guardrails over reviews.** I'd rather block a bad Terraform plan at the pipeline than catch it in a manual review. Policy-as-code and pre-merge validation are how I scale trust without scaling headcount.
- **Every system needs a failure story.** Before something ships, I want to know: what does it look like when this breaks at 3am, and can whoever's on call actually diagnose it from the dashboards alone.
- **Documentation is part of the deliverable.** A runbook that only I understand isn't done. If I can't hand off an environment to another engineer using just what's written down, I haven't finished the job.

---

## Currently Building

Moving from isolated tool demonstrations toward **larger, integrated, production-minded systems** that combine AWS, Terraform, Docker, Kubernetes, CI/CD, security, and observability into a single operating model.

**The trajectory:** *"I know this tool"* → *"I can design and operate a system using this tool."*

---

## Where I'm Headed

I want to work somewhere the infrastructure I build actually gets used under real load, where a bad deploy has consequences, so a good deploy has to be boring by design. My next step is trading solo projects for a team, real production stakes, and systems other people depend on.

---

## Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Chukwuemeka-Peter-Eze&count_private=true&timezone=Africa/Lagos&hide_border=true&theme=transparent&cache_bust=0&cache_bust=1789037438&cache_bust=1789037863&cache_bust=1789038013&cache_bust=1789056232&cache_bust=1789072569&cache_bust=1789081174&cache_bust=1789098330&cache_bust=1789123956&cache_bust=1789142857&cache_bust=1789159306&cache_bust=1789167863&cache_bust=1789184946&cache_bust=1789208417&cache_bust=1789226110&cache_bust=1789244434&cache_bust=1789253644&cache_bust=1789271823&cache_bust=1789298466&cache_bust=1789314657&cache_bust=1789331435&cache_bust=1789340378&cache_bust=1789358669&cache_bust=1789387976&cache_bust=1789415149&cache_bust=1789429441&cache_bust=1789445018&cache_bust=1789471338&cache_bust=1789490064&cache_bust=1789506008&cache_bust=1789531242&cache_bust=1789556805&cache_bust=1789576014&cache_bust=1789592571&cache_bust=1789618031&cache_bust=1789643754&cache_bust=1789662795&cache_bust=1789679125&cache_bust=1789703587&cache_bust=1789728551&cache_bust=1789747458&cache_bust=1789763869&cache_bust=1789772838&cache_bust=1789789812&cache_bust=1789813988&cache_bust=1789832199&cache_bust=1789848949&cache_bust=1789857901&cache_bust=1789877201&cache_bust=1789901722&cache_bust=1789918937&cache_bust=1789936295&cache_bust=1789945458&cache_bust=1789963436&cache_bust=1789993275&cache_bust=1790020455&cache_bust=1790034931&cache_bust=1790050137&cache_bust=1790075554&cache_bust=1790094880&cache_bust=1790110935&cache_bust=1790135879&cache_bust=1790161434&cache_bust=1790180720&cache_bust=1790198219&cache_bust=1790221939&cache_bust=1790248908&cache_bust=1790268400&cache_bust=1790284682&cache_bust=1790309223&cache_bust=1790335640&cache_bust=1790355080&cache_bust=1790370974&cache_bust=1790395928&cache_bust=1790420549&cache_bust=1790438553&cache_bust=1790455715&cache_bust=1790465112&cache_bust=1790483232&cache_bust=1790509286&cache_bust=1790527162&cache_bust=1790543120&cache_bust=1790569704&cache_bust=1790601464&cache_bust=1790629658&cache_bust=1790657865&cache_bust=1790684678&cache_bust=1790711512&cache_bust=1790726913&cache_bust=1790760428&cache_bust=1790790446&cache_bust=1790805616&cache_bust=1790830597&cache_bust=1790858621&cache_bust=1790885525&cache_bust=1790901335&cache_bust=1790933403&cache_bust=1790962725&cache_bust=1790978292&cache_bust=1791001762&cache_bust=1791026334&cache_bust=1791043007&cache_bust=1791060370&cache_bust=1791070630&cache_bust=1791090065&cache_bust=1791115148&cache_bust=1791132475&cache_bust=1791147719&cache_bust=1791175626&cache_bust=1791208858&cache_bust=1791237215&cache_bust=1791264837&cache_bust=1791291644&cache_bust=1791317070&cache_bust=1791332917&cache_bust=1791367186&cache_bust=1791398344&cache_bust=1791420535&cache_bust=1791454346&cache_bust=1791484661&cache_bust=1791507766&cache_bust=1791540829&cache_bust=1791569316&cache_bust=1791592478&cache_bust=1791624882&cache_bust=1791652069&cache_bust=1791667225&cache_bust=1791694250&cache_bust=1791721313&cache_bust=1791746623&cache_bust=1791764299&cache_bust=1791800821&cache_bust=1791839055&cache_bust=1791871525&cache_bust=1791910052&cache_bust=1791930310&cache_bust=1791950903&cache_bust=1791977242&cache_bust=1791996521&cache_bust=1792013021&cache_bust=1792036274&cache_bust=1792062241&cache_bust=1792082064&cache_bust=1792098310&cache_bust=1792122407&cache_bust=1792148356&cache_bust=1792167541&cache_bust=1792183289&cache_bust=1792192759&cache_bust=1792208227&cache_bust=1792232457&cache_bust=1792250026&cache_bust=1792268336&cache_bust=1792277796&cache_bust=1792295000&cache_bust=1792319841&cache_bust=1792337711&cache_bust=1792354709&cache_bust=1792363943&cache_bust=1792381992&cache_bust=1792413279&cache_bust=1792441580&cache_bust=1792454909&cache_bust=1792484292&cache_bust=1792505456&cache_bust=1792522951&cache_bust=1792539641&cache_bust=1792554824&cache_bust=1792581871&cache_bust=1792601498&cache_bust=1792617891&cache_bust=1792641240&cache_bust=1792668273&cache_bust=1792687910&cache_bust=1792703985&cache_bust=1792727874&cache_bust=1792754074&cache_bust=1792773795&cache_bust=1792789811&cache_bust=1792813940&cache_bust=1792838004&cache_bust=1792856198&cache_bust=1792873631&cache_bust=1792882773&cache_bust=1792900282&cache_bust=1792925930&cache_bust=1792943241&cache_bust=1792960473&cache_bust=1792969490&cache_bust=1792986911&cache_bust=1793017832&cache_bust=1793046075&cache_bust=1793060181&cache_bust=1793090751&cache_bust=1793113957&cache_bust=1793138211&cache_bust=1793162762&cache_bust=1793190193&cache_bust=1793218092&cache_bust=1793234399&cache_bust=1793266597&cache_bust=1793297590&cache_bust=1793320846&cache_bust=1793353474&cache_bust=1793382646&cache_bust=1793397801&cache_bust=1793421861&cache_bust=1793447651&cache_bust=1793466018&cache_bust=1793481136&cache_bust=1793509573&cache_bust=1793537588&cache_bust=1793561115&cache_bust=1793579081&cache_bust=1793616163&cache_bust=1793655096&cache_bust=1793685161&cache_bust=1793713854&cache_bust=1793738979&cache_bust=1793754398&cache_bust=1793788720&cache_bust=1793820697&cache_bust=1793841716&cache_bust=1793874622&cache_bust=1793907676&cache_bust=1793928317&cache_bust=1793961224&cache_bust=1793991834&cache_bust=1794012146&cache_bust=1794044728&cache_bust=1794072993&cache_bust=1794087382&cache_bust=1794114701&cache_bust=1794142669&cache_bust=1794165925&cache_bust=1794184658&cache_bust=1794222316&cache_bust=1794261898&cache_bust=1794292537&cache_bust=1794329537&cache_bust=1794351500&cache_bust=1794374529&cache_bust=1794404874&cache_bust=1794433629&cache_bust=1794464734&cache_bust=1794504367&cache_bust=1794525628&cache_bust=1794548768&cache_bust=1794579167&cache_bust=1794604558&cache_bust=1794634576&cache_bust=1794661918&cache_bust=1794685710&cache_bust=1794703960&cache_bust=1794738663&cache_bust=1794767874&cache_bust=1794790283&cache_bust=1794826046&cache_bust=1794865583&cache_bust=1794899438&cache_bust=1794939470&cache_bust=1794970008&cache_bust=1795000742&cache_bust=1795032644&cache_bust=1795054942&cache_bust=1795087061&cache_bust=1795119142&cache_bust=1795140369&cache_bust=1795172617&cache_bust=1795203971&cache_bust=1795226472&cache_bust=1795257950&cache_bust=1795287145&cache_bust=1795309308&cache_bust=1795344786&cache_bust=1795374818&cache_bust=1795397245&cache_bust=1795435124&cache_bust=1795477566&cache_bust=1795510963&cache_bust=1795557913&cache_bust=1795592457&cache_bust=1795633284&cache_bust=1795663479&cache_bust=1795710974&cache_bust=1795743238&cache_bust=1795780401&cache_bust=1795812744&cache_bust=1795835362&cache_bust=1795878881&cache_bust=1795908466&cache_bust=1795933445&cache_bust=1795973372&cache_bust=1795996123&cache_bust=1796022272&cache_bust=1796076513&cache_bust=1796137350&cache_bust=1796223452&cache_bust=1796317782&cache_bust=1796376774&cache_bust=1796416179" />

<img src="https://raw.githubusercontent.com/Chukwuemeka-Peter-Eze/Chukwuemeka-Peter-Eze/output/github-contribution-grid-snake.svg" alt="GitHub contribution snake animation" width="100%" />

</div>

---

## Connect

<div align="center">

If you're building something worth being obsessive about the infrastructure for, I'd like to hear about it.

<br/>

<a href="mailto:Chukwuemekapetereze@proton.me">
  <img src="https://img.shields.io/badge/Email-0EA5E9?style=for-the-badge&logo=protonmail&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/chukwuemekapetereze/">
  <img src="https://img.shields.io/badge/LinkedIn-0EA5E9?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://github.com/Chukwuemeka-Peter-Eze">
  <img src="https://img.shields.io/badge/GitHub-0EA5E9?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br/>

<a href="https://chukwuemekapetereze.online/">
  <img src="https://img.shields.io/badge/Portfolio-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" />
</a>
<a href="https://medium.com/@ChukwuemekaPeterEze">
  <img src="https://img.shields.io/badge/Medium-0EA5E9?style=for-the-badge&logo=medium&logoColor=white" />
</a>
<a href="https://lumpy-bubble-7b0.notion.site/My-DevOps-Knowledge-Base-39846a96f974806792e0cd92dd6bc1e8?source=copy_link">
  <img src="https://img.shields.io/badge/Knowledge%20Base-0EA5E9?style=for-the-badge&logo=notion&logoColor=white" />
</a>

<br/><br/>

📍 Nigeria. Open to global, remote and relocation opportunities

</div>

---

<div align="center">

**Cloud Engineering → DevOps → DevSecOps → Platform Engineering → SRE → Cloud Architecture**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,35:0369a1,70:0f172a,100:020617&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
