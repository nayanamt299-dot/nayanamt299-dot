<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg" />
  <!-- <source media="(prefers-color-scheme: light)" srcset="light_mode.svg" /> -->
  <source media="(prefers-color-scheme: light)" srcset="dark_mode.svg" />
  <img alt="Nayana's GitHub profile" src="dark_mode.svg" />
</picture>

<!-- ANIMATED HEADER -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Jeevandeep%20K&fontSize=52&fontColor=023020&animation=fadeIn&fontAlignY=35&desc=%F0%9F%A4%96%20AI%20Engineer%20in%20Making%20%7C%20Building%20the%20Future%20with%20Intelligence&descAlignY=55&descSize=17"/>
</div>

<!-- TYPING ANIMATION -->
<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&width=900&height=60&lines=%F0%9F%91%8B+Hello%2C+World!+I'm+Jeevandeep+K;%F0%9F%A7%A0+Turning+Ideas+into+Intelligent+Solutions;%F0%9F%A4%96+Building+AI+%26+Machine+Learning+Projects;%F0%9F%9A%80+Building+the+Future%2C+One+Commit+at+a+Time;%F0%9F%92%A1+Code+%E2%80%A2+Create+%E2%80%A2+Innovate+%E2%80%A2+Impact;%F0%9F%8E%AF+AI+%7C+ML+%7C+Data+Science+%7C+Innovation" alt="Typing SVG"/>
</div>

<!-- ANIMATED DIVIDER -->

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

<!-- BADGES ROW -->

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Jeevandeep2&label=%F0%9F%91%80%20PROFILE%20VIEWS&color=8A2BE2&style=for-the-badge" alt="Profile Views"/>
  &nbsp;

  <img src="https://img.shields.io/github/followers/Jeevandeep2?label=%E2%8F%B3%20FOLLOWERS&style=for-the-badge&color=blueviolet" alt="Followers"/>
  &nbsp;

  <img src="https://img.shields.io/github/stars/Jeevandeep2?label=%E2%AD%90%20STARS&style=for-the-badge&color=yellow" alt="Stars"/>
  &nbsp;

  <img src="https://img.shields.io/badge/OPEN%20TO-COLLABORATION-brightgreen?style=for-the-badge" alt="Open to Collab"/>
</div>

<br>

<!-- PACMAN ANIMATION -->

name: Generate Arcade Games

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write

    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Generate Arcade Games
        uses: abozanona/pacman-contribution-graph@main
        with:
          github_user_name: ${{ github.repository_owner }}
          games: 'pacman,breakout,galaga'

      - name: Push SVGs to Output Branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<br>

## 📊 GitHub Analytics

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=Jeevandeep2&theme=blue-green&hide_border=true&background=0D1117&ring=A78BFA&fire=FF6E96&currStreakLabel=A78BFA&sideLabels=A78BFA" alt="GitHub Streak"/>
</div>

<div align="center">

  <img
    height="180em"
    src="https://github-readme-stats.shion.dev/api?username=Jeevandeep2&theme=blue-green&hide_border=false&include_all_commits=false&count_private=false&show_icons=true"
    alt="Nayana's GitHub Stats"
  />

  <img
    height="180em"
    src="https://github-readme-stats.shion.dev/api/top-langs/?username=Jeevandeep2&theme=blue-green&hide_border=false&include_all_commits=false&count_private=false&layout=compact"
    alt="Nayana's Top Languages"
  />

</div>

<!-- this is pending features -->

<!-- <div align="center">
  <img
    src="./trophy.svg"
    alt="GitHub Trophies"
    width="100%"
  />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Jeevandeep2&bg_color=0d1117&color=A78BFA&line=A78BFA&point=ffffff&area=true&hide_border=true" alt="Activity Graph"/>
</div> -->

<!-- GITHUB TROPHIES -->
<!-- <div align="center">
  <img src="./trophy.svg" alt="GitHub Trophies" width="100%"/>
</div> -->

<!-- ACTIVITY GRAPH -->
<!-- <div align="center">
  <img src="./activity.svg" alt="Activity Graph" width="100%"/>
</div> -->

<h1>👋About me</h1> <br>
<p>Hell0..! I'm Nayana M T, I'm a passionate Information Science and Engineering student who loves exploring technology, solving real-world problems, and transforming innovative ideas into meaningful software solutions.</p><br>

<p>I believe technology is not just about writing code; it's about creating solutions that make people's lives easier. I'm constantly learning, experimenting, building projects, and improving my technical skills. </p><br>

★👩‍🎓Currently pursuing my Information Science and Engineering at UVCE. <br>
★🔭 I’m currently working on:Building AI-Powered applications with Machine Learning and Full Stack Developer Projects 
     Hostel Smart DNS Firewall Project-Building a smart DNS filtering system to block advertisements and trackers. <br>
★🤝 I’m looking to collaborate on: AI/ML projects, Full Stack Development , Open source , Hackathon projects and Startup
  ideas <br>
★🧠I’m looking for help with: AI/ML Model Advanced Integration , System Design and Open Source Contributions.<br>
★🌱I'm Currently Learning:Generative AI , Advanced AIML, Emerging AI Technologies. <br>
★💬Ask me About: Web Development, AI projects, ML projects, Hackathons.<br>
★💡Passionate about innovation, Problem Solving, and Building Technology for social impact.<br>
★👨‍💻 All of my projects are available at: [https://github.com/nayanamt299-dot](https://github.com/nayanamt299-dot)<br>
★🌟Fun fact:I believe every problem has a solution, and every line of code is an opportunity to create something meaningful.<br>

★📫 How to reach me: <br>
     **Email:nayanamt299@gmail.com , <br>
       GitHub : https://github.com/nayanamt299-dot <br>
        LinkedIn :https://www.linkedin.com/in/nayana-m-t-b3166338a**
       
### 🔥What Drives Me 
**•🤖 AI-First Mindset** — Exploring how intelligent technology can solve real-world problems.
**•💡 Builder's Mindset** — Turning creative ideas into practical projects and meaningful products.
**•🌍 Social Impact** — Building technology that makes a positive difference in people's lives.
**•🧩 Problem Solver** — Breaking complex problems into smaller, understandable solutions.
**•🚀Continuous Growth** — Learning, experimenting, improving, and never stopping.


## 💜 "First, solve the problem. Then, write the code." 💜

## 🛠️ Tech Arsenal
<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://developer.android.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/android/android-original-wordmark.svg" alt="android" width="40" height="40"/> </a> <a href="https://www.arduino.cc/" target="_blank" rel="noreferrer"> <img src="https://cdn.worldvectorlogo.com/logos/arduino-1.svg" alt="arduino" width="40" height="40"/> </a> <a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="aws" width="40" height="40"/> </a> <a href="https://getbootstrap.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain-wordmark.svg" alt="bootstrap" width="40" height="40"/> </a> <a href="https://www.cprogramming.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="c" width="40" height="40"/> </a> <a href="https://www.w3schools.com/cpp/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="40" height="40"/> </a> <a href="https://www.w3schools.com/css/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="css3" width="40" height="40"/> </a> <a href="https://expressjs.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original-wordmark.svg" alt="express" width="40" height="40"/> </a> <a href="https://firebase.google.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/firebase/firebase-icon.svg" alt="firebase" width="40" height="40"/> </a> <a href="https://www.w3.org/html/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="html5" width="40" height="40"/> </a> <a href="https://www.adobe.com/in/products/illustrator.html" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/adobe_illustrator/adobe_illustrator-icon.svg" alt="illustrator" width="40" height="40"/> </a> <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/> </a> <a href="https://kotlinlang.org" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kotlinlang/kotlinlang-icon.svg" alt="kotlin" width="40" height="40"/> </a> <a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="40" height="40"/> </a> <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="40" height="40"/> </a> <a href="https://nextjs.org/" target="_blank" rel="noreferrer"> <img src="https://cdn.worldvectorlogo.com/logos/nextjs-2.svg" alt="nextjs" width="40" height="40"/> </a> <a href="https://nodejs.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="nodejs" width="40" height="40"/> </a> <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="40" height="40"/> </a> <a href="https://www.php.net" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg" alt="php" width="40" height="40"/> </a> <a href="https://postman.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/getpostman/getpostman-icon.svg" alt="postman" width="40" height="40"/> </a> <a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/> </a> <a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="40" height="40"/> </a> <a href="https://reactnative.dev/" target="_blank" rel="noreferrer"> <img src="https://reactnative.dev/img/header_logo.svg" alt="reactnative" width="40" height="40"/> </a> <a href="https://www.tensorflow.org" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/tensorflow/tensorflow-icon.svg" alt="tensorflow" width="40" height="40"/> </a> </p><br>
  <!-- <source media="(prefers-color-scheme: light)" srcset="light_mode.svg" /> -->
  <source media="(prefers-color-scheme: light)" srcset="dark_mode.svg" />
  <img alt="Nayana's GitHub profile" src="dark_mode.svg" />
</picture>

<!-- ANIMATED HEADER -->
<br/>
<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Dev Quote"/>
</div>

<div align="center">
</div>

<!-- <div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&color=gradient&customColorList=12,20,24&height=110&section=header&text=Let's%20Connect%20and%20Build%20Together&fontSize=38&fontColor=fff&animation=twinkling&fontAlignY=45&desc=Let's%20Build%20Like%20minded%20peoples%20Connection&descAlignY=68&descSize=15" alt="Hostel DNS Filtering">
</div> -->

<div align="center">
  <a href="https://www.linkedin.com/in/nayana-m-t-b3166338a"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.instagram.com/nayanatippeswamy19?dmpr=MTFoeTY0azNwcHpvYQ=="><img src="https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white" alt="Instagram"/></a>
  <a href="mailto:nayanamt299@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836.svg?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</div>
<br/>

<!-- FOOTER TYPING ANIMATION -->
<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=3000&pause=800&color=38BDF8&center=true&vCenter=true&width=900&height=60&lines=%F0%9F%99%8F+Thanks+for+visiting+my+profile!;%E2%AD%90+Star+a+repo+if+you+liked+something;%F0%9F%A4%9D+Open+to+collaborations+%26+open+source;%F0%9F%8C%B1+Always+learning%2C+always+building;%F0%9F%93%AB+Let's+connect+and+create+something+amazing;%F0%9F%9A%80+See+you+in+the+next+commit!" alt="Footer Typing SVG"/>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&animation=twinkling" alt="Footer"/>
</div>
