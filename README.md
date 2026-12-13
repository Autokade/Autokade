<img src="assets/hero.svg" width="100%" alt="Chinmay Shandilya: Quant, Data Science, Machine Learning, DevOps" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&height=36&lines=%3E+forecast.fit(nse_stocks);%3E+backtest(strategy%2C+vs%3D%22buy_and_hold%22);%3E+risk+%3D+bert+%2B+lstm+%2B+garch;%3E+git+push+origin+main" alt="Typing animation" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chinmay-shandilya-90427128a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.leetcode.com/shandilyachinmay"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:shandilyachinmay@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=autokade&style=for-the-badge&color=1f6feb&label=PROFILE+VIEWS" alt="Profile views" />
</p>

---

### ⚡ Right now

```diff
+ shipped    InfraPulse, Terraform + Jenkins + Ansible on Azure with SLO burn-rate alerts and chaos tests
+ shipped    NanoPaaS, push-to-deploy with Jenkins CI as code, health-checks and zero-downtime swaps
+ applying   quantitative research and Python engineering internships (full-time, 6 months)
+ studying   B.Tech Computer Engineering @ Thapar, elective in Derivatives and Financial Markets
- next       Jenkins + GitOps on Kubernetes (Argo CD, canary rollouts, signed images)
```

---

### 🛰️ Featured work

<a href="https://github.com/ST3ALT4/Arvia"><img src="assets/featured-arvia.svg" width="100%" alt="ARVIA: NSE equity research and ML forecasting platform" /></a>

<details>
<summary><b>How ARVIA works</b> (click to open)</summary>

<br/>

```mermaid
flowchart LR
    A([yfinance<br/>market data]) --> B[feature<br/>engineering]
    B --> C[9 models<br/>PyTorch · LightGBM · XGBoost]
    C --> D{{outlook score<br/>5D · 20D · 60D}}
    D --> E[(hold-out backtest<br/>vs buy-and-hold)]
    D --> F[daily digest<br/>+ research briefs]
```

</details>

<a href="https://github.com/Autokade/InfraPulse"><img src="assets/featured-infrapulse.svg" width="100%" alt="InfraPulse: Terraform, Jenkins and Ansible on Azure with SLO burn-rate alerts and chaos experiments" /></a>

<details>
<summary><b>How InfraPulse works</b> (click to open)</summary>

<br/>

```mermaid
flowchart LR
    A([git push]) --> B[Jenkins as code<br/>tflint · Checkov · Trivy]
    B --> C[Terraform<br/>plan · approval · apply]
    B --> D[Ansible<br/>managed-identity deploy]
    C --> E[(Azure VMs)]
    D --> E
    E --> F{{Prometheus · Loki<br/>SLO burn-rate alerts}}
    F --> G([Discord])
```

- **Gated delivery:** tflint, Checkov, Trivy and unit-tested alert rules are hard gates; infra changes need approval
- **No secrets in code:** managed identity for image pulls, secrets as files, Entra-only Terraform state
- **SRE:** SLOs with multi-window burn-rate alerts, runbooks, and a chaos experiment that found (and fixed) a real flaw
- **11 ADRs** documenting every decision, on a $100 student credit with no card

</details>

<a href="https://github.com/Autokade/NanoPaaS"><img src="assets/featured-nanopaas.svg" width="100%" alt="NanoPaaS: push-to-deploy platform with Jenkins CI and zero-downtime swaps" /></a>

---

### 🧪 More builds

<p align="center">
  <img src="assets/cards/risk-pipeline.svg" width="49%" alt="Market Risk Pipeline" />
  <img src="assets/cards/binance-bot.svg" width="49%" alt="Binance Futures Bot" />
</p>
<p align="center">
  <img src="assets/cards/safespaceai.svg" width="49%" alt="SafeSpaceAI" />
  <img src="assets/cards/hanaverse.svg" width="49%" alt="HanaVerse" />
</p>
<p align="center">
  <img src="assets/cards/crm-email.svg" width="49%" alt="CRM Email Engine" />
  <img src="assets/cards/ab-test.svg" width="49%" alt="Simpson's Paradox A/B Test" />
</p>

---

### 🧰 Toolbox

| | |
|:--|:--|
| **Languages** | <img src="https://skillicons.dev/icons?i=py,java,c,cpp,js,ts,matlab&theme=dark" height="40" alt="Python, Java, C, C++, JavaScript, TypeScript, MATLAB" /> |
| **Quant, data and ML** | <img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark" height="40" alt="PyTorch, scikit-learn" /> <br/> ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02A84F?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square) ![BERT](https://img.shields.io/badge/BERT-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![GARCH](https://img.shields.io/badge/GARCH-8957e5?style=flat-square) ![SHAP · LIME](https://img.shields.io/badge/SHAP%20·%20LIME-6e40c9?style=flat-square) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) |
| **Backend and data** | <img src="https://skillicons.dev/icons?i=django,fastapi,nodejs,express,mysql,postgres,mongodb,redis,sqlite&theme=dark" height="40" alt="Django, FastAPI, Node.js, Express, MySQL, PostgreSQL, MongoDB, Redis, SQLite" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind,bootstrap,babel,pug,figma&theme=dark" height="40" alt="React, Next.js, HTML, CSS, Tailwind, Bootstrap, Babel, Pug, Figma" /> |
| **DevOps and cloud** | <img src="https://skillicons.dev/icons?i=docker,jenkins,githubactions,terraform,prometheus,git,azure,linux&theme=dark" height="40" alt="Docker, Jenkins, GitHub Actions, Terraform, Prometheus, Git, Azure, Linux" /> <br/> ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-F2CC0C?style=flat-square&logo=grafana&logoColor=black) ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-8957e5?style=flat-square) |
| **Robotics and LLM apps** | <img src="https://skillicons.dev/icons?i=ros,arduino&theme=dark" height="40" alt="ROS, Arduino" /> ![Gazebo](https://img.shields.io/badge/Gazebo-FF6F00?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) |

---

### 🏅 Experience and credentials

```text
 2023 ──● B.Tech Computer Engineering begins, Thapar Institute
        │
 2025 ──● UAV Engineering Intern, ELC Internship, Thapar
        │   autonomous navigation in ROS2 + Gazebo, 20+ simulation runs, +30% path accuracy
        │
 2026 ──● ARVIA (NSE research platform) · NanoPaaS (push-to-deploy)
        │   InfraPulse (IaC + SRE on Azure: SLOs, alerting, chaos engineering)
        │
 2027 ──○ graduating in May, open to a full-time 6-month internship
```

<p>
  <img src="https://img.shields.io/badge/Microsoft-Azure%20Fundamentals%20(AZ--900)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="AZ-900" />
  <img src="https://img.shields.io/badge/IBM-Data%20Science%20Professional-054ADA?style=flat-square&logo=ibm&logoColor=white" alt="IBM Data Science" />
  <img src="https://img.shields.io/badge/Meta-Front--End%20Developer-0467DF?style=flat-square&logo=meta&logoColor=white" alt="Meta Front-End Developer" />
  <img src="https://img.shields.io/badge/GSSoC-Open%20Source%20Contributor-f78166?style=flat-square" alt="GSSoC" />
</p>

---

### 📈 Activity

<img src="metrics.svg" width="100%" alt="GitHub activity, contribution calendar and languages" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Autokade/Autokade/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Autokade/Autokade/output/github-snake.svg" />
  <img width="100%" alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/Autokade/Autokade/output/github-snake-dark.svg" />
</picture>

<p align="center"><sub>Built with hand-made SVGs in <code>assets/</code>. Market chart in the header is illustrative.</sub></p>
