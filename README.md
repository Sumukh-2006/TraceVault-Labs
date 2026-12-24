<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" width="100%" alt="TraceVault Labs: Software engineering, from requirements to fuzzing.">
</picture>

<br><br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="Pytest">
<img src="https://img.shields.io/badge/Hypothesis-6366f1?style=flat-square" alt="Hypothesis">
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira">
<img src="https://img.shields.io/badge/UML-444c56?style=flat-square" alt="UML">

</div>

## Watch it in under a minute

https://github.com/user-attachments/assets/905a6f34-5974-400f-94a1-bb82d78a26c3

## What this is

Seven labs that walk through building software properly, from the first requirement to automated bug hunting. The first three design **TraceVault**, a system that would collect audit logs from many tools and hide personal data. The rest put engineering practices to work on real code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
  <img src="docs/assets/flow-light.svg" width="100%" alt="Plan, design, build, review, test">
</picture>

## Highlights

<table>
  <tr>
    <td width="33%" valign="top"><h3>38% to 100%</h3>Line coverage on a tax calculator, with every branch tested too.</td>
    <td width="33%" valign="top"><h3>Bugs found by fuzzing</h3>Random inputs crashed a parser that normal tests said was fine. Then I fixed it.</td>
    <td width="33%" valign="top"><h3>A broken game, fixed</h3>Lives, moving rafts, high scores and a day-night cycle added to an arcade game.</td>
  </tr>
</table>

## The labs

| Lab | Topic | What came out of it |
|---|---|---|
| [1](Lab-1) | Requirements | Use cases and acceptance criteria for TraceVault |
| [2](Lab-2) | Agile planning | Kanban, Scrum and bug tracking in Jira |
| [3](Lab-3) | Architecture | Component diagram and a case for microservices |
| [4](Lab-4) | AI-assisted coding | Traffic Escape, a playable Pygame game |
| [5](Lab-5) | Static analysis | A loan calculator cleaned up with Bandit, Flake8 and Pylint |
| [6](Lab-6) | Test coverage | 30 tests reaching 100% line and branch coverage |
| [7](Lab-7) | Fuzz testing | A tax parser hardened with Hypothesis |

<table>
  <tr>
    <td width="50%"><img src="Lab-6/LAB6/screenshots/branch_coverage.png" alt="Full branch coverage report"><br><b>Lab 6:</b> every branch covered</td>
    <td width="50%"><img src="Lab-7/screenshots/ss2_pytest_failing_buggy.png" alt="Fuzz tests exposing bugs"><br><b>Lab 7:</b> fuzzing exposes hidden crashes</td>
  </tr>
</table>

## Play the game

```bash
git clone https://github.com/Sumukh-2006/TraceVault-Labs.git
cd TraceVault-Labs/Lab-4/50_traffic-escape
pip install -r requirements.txt
python main.py
```

> TraceVault itself is a design exercise. This repo holds its requirements, plans and architecture, not a working audit system.

For a walkthrough of every file, see the [lab guide](docs/LAB_GUIDE.md).

## Who built it

[**Sumukh Shandilya**](https://github.com/Sumukh-2006), for the Software Engineering course at PES University.
