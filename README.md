<a href="https://kotsaras.dev">
  <img src="assets/hero.svg" width="100%" alt="Konstantinos Kotsaras. Multi-agent AI systems and test automation, Athens, Greece. Open to remote and relocation. Thesis graded 10/10, regression pass rate 94.8% at Nokia, GPA 9.1.">
</a>

<p align="center">
  <br>
  <a href="https://kotsaras.dev"><img src="https://img.shields.io/badge/kotsaras.dev-6366f1?style=for-the-badge" alt="Website: kotsaras.dev"></a>
  <a href="https://www.linkedin.com/in/kkotsaras/"><img src="https://img.shields.io/badge/LinkedIn-0a0d1f?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://kotsaras.dev/Konstantinos-Kotsaras-CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-0a0d1f?style=for-the-badge&labelColor=0a0d1f&color=22d3ee" alt="CV as PDF"></a>
  <img src="https://img.shields.io/badge/open_to-remote_·_relocation-0a0d1f?style=for-the-badge&labelColor=0a0d1f&color=34d399" alt="Open to remote and relocation">
</p>

<br>

I build systems that put language models to work on real tasks, and I spent a year testing telecom software for a living, which left me unusually suspicious of things that only work in a demo. My thesis was a five-agent retrieval framework. My day job was taking a regression suite from 8% passing to 94.8%.

<br>

## Selected work

### Multi-agent MCP: my B.Sc. thesis

<a href="https://github.com/kotsarakos/multi-agent-mcp">
  <img src="assets/thesis.svg" width="100%" alt="Thesis architecture: the user's question goes to the Planner, which reasons and plans a task graph. Retrieval picks one of 29 MCP servers, the Executor runs a think, tool call, observe loop, the Answer agent packages results and the Verifier returns pass, fail or impossible to the Planner, which replans on failure and finally writes the answer">
</a>

*Development of a Multi-Agent System for Efficient Retrieval-Augmented Generation in Generative AI Systems*, Harokopio University of Athens, graded **10/10**.

Instead of one model with every tool stuffed into its prompt, five specialised agents work over one shared state and reach tools through the Model Context Protocol:

- **Planner** sits at the centre of the loop. It turns the query into a graph of tasks (tasks in a step run in parallel; later steps build on verified earlier ones), reasons through steps that need no tools itself, and writes the final answer once every step has passed.
- **Retrieval** picks the right MCP server for each task, out of 29, and skips servers that already failed it.
- **Executor** runs a ReAct loop (thought, tool call, observation) and blocks repeated calls, so it can't spin forever.
- **Answer** packages the raw tool output so it can be checked.
- **Verifier** passes the step, fails it so the Planner replans with the failure history, or rules the query impossible, which gets an honest "could not find it" instead of a guess.

**Benchmarked head-to-head** against the official [MCP-Bench](https://github.com/Accenture/mcp-bench) runner on the same 104 tasks with the same judge: ahead on 3 of 4 models, with the clearest gain in schema understanding, where the Executor and Verifier catch malformed tool calls before they count.

| Model | This system | Official runner |
|---|---:|---:|
| `gemma-4-31b-it` | **0.657** | 0.647 |
| `qwen3.5-9b` | **0.588** | 0.586 |
| `llama-3.3-70b-instruct` | **0.545** | 0.538 |
| `gemma-3-12b-it` | 0.496 | **0.508** |

<sub><b>LangGraph</b> · <b>Model Context Protocol</b> · <b>ReAct</b> · Python · MCP-Bench</sub>

[Source code](https://github.com/kotsarakos/multi-agent-mcp) · [Read the thesis](https://estia.hua.gr/handle/123456789/22490)

<br>

### Gridwise: a data studio whose AI shows its work

<a href="https://github.com/kotsarakos/gridwise-data-studio">
  <img src="assets/gridwise.svg" width="100%" alt="Gridwise: a table of sales by city, with Ask Wise answering that Thessaloniki sold the most">
</a>

A self-hosted web app for the spreadsheets people already have: open CSV, Excel or JSON files, edit them like a spreadsheet with every change undoable, and see statistics, summaries and charts for any column.

Its assistant, **Ask Wise**, is built to be checked rather than trusted. The model never reads the table. It answers with read-only SQL, run by the server on a sandboxed copy that holds only that table, and every query is listed under the answer. If it replies without looking at the data, the answer is held back. Clean-ups, new columns and deletions are only ever proposed; a person applies them, as one step that **Undo** takes back.

<sub><b>FastAPI</b> · <b>SQLite</b> · <b>React 19</b> · <b>TypeScript</b> · <b>OpenAI-compatible tool calling</b> · <b>Docker</b> · 200+ tests in CI</sub>

[Repository](https://github.com/kotsarakos/gridwise-data-studio) · [Releases](https://github.com/kotsarakos/gridwise-data-studio/releases)

<br>

### Test automation that moves a number

<img src="assets/pass-rate.svg" width="100%" alt="Regression pass rate at Nokia: 8% before, 94.8% after">

At Nokia I owned quality for telecom software: Robot Framework suites, Python automation, and CI/CD pipelines validating Kubernetes-based services. The team's regression pass rate went from 8% to 94.8%.

The tooling was the easy half. The hard half was separating the failures that meant something from the ones that were the suite's own fault, which is the work that makes a number like that hold.

<sub><b>Robot Framework</b> · <b>Python</b> · <b>Docker</b> · <b>Kubernetes</b> · <b>CI/CD</b></sub>

<br>

## Path

<img src="assets/timeline.svg" width="100%" alt="Timeline: B.Sc. at Harokopio University 2022 to 2026, Hive Robotics in 2023, private tutor 2023 to 2025, Erasmus+ at AGH Krakow 2024 to 2025, Nokia 2025 to 2026">

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>EXPERIENCE</sub><br><br>
      <b>Software Test Automation Engineer</b><br>
      Nokia, Athens · <sub>Jul 2025 – Jul 2026</sub><br>
      <sub>Robot Framework, Python, Docker, Kubernetes, CI/CD. Raised the team's regression pass rate from 8% to 94.8%.</sub>
      <br><br>
      <b>Private tutor</b><br>
      Freelance, Athens · <sub>Jul 2023 – Jun 2025</sub><br>
      <sub>One-on-one preparation in Mathematics, Economics and Computer Science for the national university entrance exams.</sub>
      <br><br>
      <b>Space robotics team</b><br>
      Hive Robotics, Harokopio University · <sub>2023</sub><br>
      <sub>European Rover Challenge 2023, qualified for the world finals. Marketing and project management.</sub>
    </td>
    <td width="50%" valign="top">
      <sub>EDUCATION</sub><br><br>
      <b>B.Sc. Informatics &amp; Telematics</b><br>
      Harokopio University of Athens · <sub>Sep 2022 – Jun 2026</sub><br>
      <sub>GPA 9.1/10. Algorithms, software engineering, networking, machine learning, AI systems.</sub>
      <br><br>
      <b>Erasmus+ exchange, Computer Science</b><br>
      AGH University of Krakow, Poland · <sub>Sep 2024 – Mar 2025</sub><br>
      <sub>Graded 5/5.</sub>
    </td>
  </tr>
</table>

<br>

## Toolbox

<table>
  <tr>
    <td width="130"><sub>AI</sub></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0a0d1f?style=for-the-badge&logo=python&logoColor=3b82f6" alt="Python">
      <img src="https://img.shields.io/badge/LangGraph-0a0d1f?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph">
      <img src="https://img.shields.io/badge/MCP-0a0d1f?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol">
      <img src="https://img.shields.io/badge/PyTorch-0a0d1f?style=for-the-badge&logo=pytorch&logoColor=ee4c2c" alt="PyTorch">
      <img src="https://img.shields.io/badge/RAG-0a0d1f?style=for-the-badge" alt="RAG">
    </td>
  </tr>
  <tr>
    <td><sub>Testing</sub></td>
    <td>
      <img src="https://img.shields.io/badge/Robot_Framework-0a0d1f?style=for-the-badge&logo=robotframework&logoColor=white" alt="Robot Framework">
      <img src="https://img.shields.io/badge/pytest-0a0d1f?style=for-the-badge&logo=pytest&logoColor=0a9edc" alt="pytest">
      <img src="https://img.shields.io/badge/Selenium-0a0d1f?style=for-the-badge&logo=selenium&logoColor=43b02a" alt="Selenium">
      <img src="https://img.shields.io/badge/JUnit-0a0d1f?style=for-the-badge&logo=junit5&logoColor=25a162" alt="JUnit">
    </td>
  </tr>
  <tr>
    <td><sub>Web</sub></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-0a0d1f?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI">
      <img src="https://img.shields.io/badge/React-0a0d1f?style=for-the-badge&logo=react&logoColor=61dafb" alt="React">
      <img src="https://img.shields.io/badge/TypeScript-0a0d1f?style=for-the-badge&logo=typescript&logoColor=3178c6" alt="TypeScript">
      <img src="https://img.shields.io/badge/SQLite-0a0d1f?style=for-the-badge&logo=sqlite&logoColor=7fb3d5" alt="SQLite">
      <img src="https://img.shields.io/badge/Vite-0a0d1f?style=for-the-badge&logo=vite&logoColor=a78bfa" alt="Vite">
    </td>
  </tr>
  <tr>
    <td><sub>Infrastructure</sub></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-0a0d1f?style=for-the-badge&logo=docker&logoColor=2496ed" alt="Docker">
      <img src="https://img.shields.io/badge/Kubernetes-0a0d1f?style=for-the-badge&logo=kubernetes&logoColor=326ce5" alt="Kubernetes">
      <img src="https://img.shields.io/badge/Jenkins-0a0d1f?style=for-the-badge&logo=jenkins&logoColor=d24939" alt="Jenkins">
      <img src="https://img.shields.io/badge/GitLab_CI-0a0d1f?style=for-the-badge&logo=gitlab&logoColor=fc6d26" alt="GitLab CI">
      <img src="https://img.shields.io/badge/GitHub_Actions-0a0d1f?style=for-the-badge&logo=githubactions&logoColor=2088ff" alt="GitHub Actions">
      <img src="https://img.shields.io/badge/Ansible-0a0d1f?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
      <img src="https://img.shields.io/badge/Linux-0a0d1f?style=for-the-badge&logo=linux&logoColor=fcc624" alt="Linux">
    </td>
  </tr>
</table>

<br>

## Repositories

All open source. A few worth opening:

<table>
  <tr><td colspan="3"><sub>AI &amp; MACHINE LEARNING</sub></td></tr>
  <tr>
    <td width="33%" valign="top"><a href="https://github.com/kotsarakos/multi-agent-mcp"><b>multi-agent-mcp</b></a><br><sub>Multi-agent system over MCP: DAG planning, ReAct execution, replanning</sub></td>
    <td width="33%" valign="top"><a href="https://github.com/kotsarakos/computer-vision-pytorch"><b>computer-vision-pytorch</b></a><br><sub>Classification, segmentation and detection; CNNs against Transformers</sub></td>
    <td width="33%" valign="top"><a href="https://github.com/kotsarakos/ml-neural-networks"><b>ml-neural-networks</b></a><br><sub>A neural network from scratch in NumPy, compared with PyTorch</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/kotsarakos/attention-and-vision-transformers"><b>attention-and-vision-transformers</b></a><br><sub>Attention implemented from scratch in NumPy, then Vision Transformers</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/link-prediction-benchmarks"><b>link-prediction-benchmarks</b></a><br><sub>Link prediction on the Cora graph, from classical heuristics up</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/EigenFaces-PCA-Face-Recognition"><b>EigenFaces-PCA-Face-Recognition</b></a><br><sub>Face recognition with EigenFaces and PCA</sub></td>
  </tr>
  <tr><td colspan="3"><sub>TEST AUTOMATION &amp; QA</sub></td></tr>
  <tr>
    <td valign="top"><a href="https://github.com/kotsarakos/JavaWebTesting"><b>JavaWebTesting</b></a><br><sub>Automated website and UI tests in Java</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/auth-validation-pytest"><b>auth-validation-pytest</b></a><br><sub>Sign-up validation, covered with pytest</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/calculator-tests"><b>calculator-tests</b></a><br><sub>A pytest suite, exceptions included</sub></td>
  </tr>
  <tr><td colspan="3"><sub>DEVOPS &amp; SYSTEMS</sub></td></tr>
  <tr>
    <td valign="top"><a href="https://github.com/kotsarakos/ansible"><b>ansible</b></a><br><sub>Ansible automation for a Spring project</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/ssl-certificate-checker"><b>ssl-certificate-checker</b></a><br><sub>Fetches a site's certificate and checks when it expires</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/multi-threading-file-processing"><b>multi-threading-file-processing</b></a><br><sub>Processes and threads in C, over one data file</sub></td>
  </tr>
  <tr><td colspan="3"><sub>SOFTWARE ENGINEERING</sub></td></tr>
  <tr>
    <td valign="top"><a href="https://github.com/kotsarakos/gridwise-data-studio"><b>gridwise-data-studio</b></a><br><sub>Self-hosted data studio with an AI that shows its work</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/myCalendar_Project"><b>myCalendar_Project</b></a><br><sub>Java app for tasks and appointments in .ics files</sub></td>
    <td valign="top"><a href="https://github.com/kotsarakos/Mesa_Tora_Project"><b>Mesa_Tora_Project</b></a><br><sub>Urban commuting app: e-tickets, live tracking, occupancy</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/kotsarakos/Olympics_Sql"><b>Olympics_Sql</b></a><br><sub>An Olympics database in SQL</sub></td>
    <td></td>
    <td></td>
  </tr>
</table>

<p align="right"><a href="https://github.com/kotsarakos?tab=repositories">All repositories →</a></p>

<br>

<a href="https://kotsaras.dev">
  <img src="assets/footer.svg" width="100%" alt="Full CV and project write-ups at kotsaras.dev">
</a>
