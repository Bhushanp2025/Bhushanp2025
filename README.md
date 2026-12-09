
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:4B0082,100:00D4FF&height=220&section=header&text=BHUSHAN%20RATHOD&fontSize=48&fontColor=00FFFF&animation=twinkling"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=20&color=00FFFF&center=true&vCenter=true&width=600&lines=Java+%7C+DSA+%7C+LeetCode;Building+Problem+Solving+Skills;150+Problems+Challenge"/>

### ⚡ THE CODING JOURNEY ⚡

<img src="https://img.shields.io/badge/FOCUS-DATA%20STRUCTURES-00FFFF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/LANGUAGE-JAVA-9D4EDD?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TARGET-150%20PROBLEMS-00FFFF?style=for-the-badge"/>

</div>

---

## 🧑‍💻 About Me

- 🎓 B.Tech Computer Technology Student
- 💻 Java & Data Structures and Algorithms
- 🧠 Problem Solving Enthusiast
- 🤖 Exploring AI and Automation
- 🔐 Interested in Cybersecurity
- 🚀 Goal: 150+ LeetCode Problems

## 📊 DSA Progress

| Difficulty | Solved | Target |
|---|---:|---:|
| 🟢 Easy | 0 | 50 |
| 🟡 Medium | 0 | 70 |
| 🔴 Hard | 0 | 30 |
| **Total** | **0** | **150** |

## 🧩 DSA Topics

`Arrays` `Strings` `Hashing` `Two Pointers`  
`Binary Search` `Linked Lists` `Trees` `Graphs`  
`Stack` `Queue` `Greedy` `Dynamic Programming`

## 💻 Tech Stack

<img src="https://skillicons.dev/icons?i=java,python,cpp,git,github,vscode"/>

## 📈 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&theme=tokyonight&show_icons=true&hide_border=true"/>

<img src="https://streak-stats.demolab.com?user=YOUR_GITHUB_USERNAME&theme=tokyonight&hide_border=true"/>

</div>


name: GitHub Profile 3D Contribution Graph

on:
  schedule:
    - cron: "0 18 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Generate 3D contribution graph
        uses: yoshi389111/github-profile-3d-contrib@v0.9.3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}

      - name: Commit generated files
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A profile-3d-contrib/
          git diff --cached --quiet || git commit -m "Update 3D contribution graph"
          git push




### 🚀 DEVELOPER • LEARNER • PROBLEM SOLVER

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=19&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=Welcome+to+my+DSA+Dashboard;Java+%2B+Problem+Solving;Building+My+Developer+Journey"/>

</div>







