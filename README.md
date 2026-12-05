<a href="https://akshatmathur0826.github.io"><picture><source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg"/><img src="assets/header-dark.svg" width="100%" alt="Akshat Mathur: Data Engineering, Machine Learning, Computer Vision, Mobile Development"/></picture></a>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&width=700&height=40&lines=Software+engineer+%26+AI+researcher;Shipping+full-stack+products,+end+to+end;Turning+depth+cameras+into+real-time+coaches;Taking+ML+from+prototype+to+publication" alt="Typing intro"/>
</p>

<p align="center">
  <a href="https://akshatmathur0826.github.io"><picture><source media="(prefers-color-scheme: light)" srcset="assets/button-light.svg"/><img src="assets/button-dark.svg" width="380" alt="Explore my interactive portfolio"/></picture></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/akshat-mathur26/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?user=QtfPpagAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
</p>

## 👋 About me

```python
akshat = {
    "focus":     ["data engineering", "machine learning", "recommender systems", "computer vision"],
    "building":  ["real-time pose tracking", "LLM-powered agents", "mobile apps"],
}
```

## 📄 Publications

- **A Self-mirroring Avatar for Real-Time Vision-Based Fatigue Detection and Feedback in Strength Training**<br/>
  <sub>**Akshat Mathur**, Katia Bourahmoune, Karlos Ishac · *ACM VRST 2026* · [DOI](https://doi.org/10.1145/3822517.3849957)</sub>
- **Augmented Athlete: Real-Time Fatigue Detection and Embodied Avatar Coaching in Strength Training**<br/>
  <sub>**Akshat Mathur**, Katia Bourahmoune, Karlos Ishac · *ACM Augmented Humans 2026* · [DOI](https://doi.org/10.1145/3795011.3797352)</sub>
- **Personality Matters: Evaluating Avatar Personas as Social Interfaces for Japanese Language Learning**<br/>
  <sub>Wenxi Ma, Zhenyu Li, **Akshat Mathur**, Katia Bourahmoune, Karlos Ishac · *ACM Augmented Humans 2026* · [DOI](https://doi.org/10.1145/3795011.3797362)</sub>

<sub>All papers on <a href="https://scholar.google.com/citations?user=QtfPpagAAAAJ&hl=en">Google Scholar</a></sub>

## 🚀 Featured projects

<sub>Click a card to open the code, or expand <b>How it works</b> for the details.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/fatigueDetectionInSportPlayers"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-augmented-athlete-light.svg"/><img src="assets/card-augmented-athlete-dark.svg" width="100%" alt="Augmented Athlete"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li>An OAK-D Pro Wide stereo camera streams colour and depth; MediaPipe Pose finds the body landmarks in each frame.</li><li>Landmarks are lifted to 3D using Kalman-filtered depth, then joint modules track shoulder, elbow, trunk and squat (knee, hip) angles.</li><li>Reps are segmented automatically and a fatigue score is computed from the last three completed reps.</li><li>An avatar coach adapts its posture and breathing to your fatigue, with a pacing bell and an optional health bar.</li><li>Evaluated in a 16-participant user study comparing three feedback conditions (baseline, health bar, adaptive avatar).</li><li>Published at ACM Augmented Humans 2026 and ACM VRST 2026 (see Publications above).</li></ul><p><a href="https://github.com/akshatmathur0826/fatigueDetectionInSportPlayers">Code</a></p></details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/clearance"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-clearance-light.svg"/><img src="assets/card-clearance-dark.svg" width="100%" alt="Clearance"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li><b>Ramp gradient:</b> averages the accelerometer for two seconds once the phone settles, calibrated against its own flat reading.</li><li><b>Doorway width:</b> two taps on the live AR camera view (ARKit / ARCore).</li><li><b>Offline first:</b> a reading that can't upload within 8 seconds is queued on the phone and synced later.</li><li>Readings build up per entrance; two independent confirmations mark a venue as verified.</li><li>Team of four for COMP5216 Mobile Computing (Firebase Auth + Firestore, Expo Router).</li></ul><p><a href="https://github.com/akshatmathur0826/clearance">Code</a></p></details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/recsys"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-recsys-light.svg"/><img src="assets/card-recsys-dark.svg" width="100%" alt="Top Rated, Really?"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li>Three approaches built step by step in notebooks: a popularity baseline, a content-based recommender and an ML model.</li><li>Asks whether &ldquo;top rated&rdquo; is actually a good recommendation, compared with personalised approaches.</li><li>A React + Vite web app lets you explore the recommendations interactively, deployed on Vercel.</li></ul><p><a href="https://github.com/akshatmathur0826/recsys">Code</a> · <a href="https://recsys-topaz.vercel.app">Live demo</a></p></details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/groceryAgent"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-grocery-agent-light.svg"/><img src="assets/card-grocery-agent-dark.svg" width="100%" alt="Grocery Agent"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li>Upload a photo of a handwritten or printed list; Gemini 1.5 Flash transcribes it (multimodal OCR).</li><li>Natural-language search resolves several items at once (&ldquo;milk, eggs and bread&rdquo;) with fuzzy matching.</li><li>Learns from order history to predict restocks and suggest your most-ordered brand.</li><li>Flask web app with a LangChain agent and a persistent basket.</li></ul><p><a href="https://github.com/akshatmathur0826/groceryAgent">Code</a></p></details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/eatezy"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-eatezy-light.svg"/><img src="assets/card-eatezy-dark.svg" width="100%" alt="EatEzy"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li>Food-court ordering: browse malls → restaurants → menus, then place an order.</li><li>A separate restaurant app manages incoming orders.</li><li>Spring Boot REST API (controllers, services, JPA repositories) on PostgreSQL, containerised with Docker.</li><li>Code: <a href="https://github.com/akshatmathur0826/eatezy">customer app</a> · <a href="https://github.com/akshatmathur0826/eatezyrestouser">restaurant app</a> · <a href="https://github.com/akshatmathur0826/eatezyBackend">backend</a></li></ul><p><a href="https://github.com/akshatmathur0826/eatezy">Code</a> · <a href="https://eatezy.vercel.app">Live demo</a></p></details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/akshatmathur0826/Data-Visualization-using-ReactJS"><picture><source media="(prefers-color-scheme: light)" srcset="assets/card-dataviz-light.svg"/><img src="assets/card-dataviz-dark.svg" width="100%" alt="Data Visualization"/></picture></a>
<details><summary><b>How it works</b></summary><ul><li>React components render datasets as interactive charts and dashboards.</li><li>One of my early frontend projects, deployed on Vercel.</li></ul><p><a href="https://github.com/akshatmathur0826/Data-Visualization-using-ReactJS">Code</a> · <a href="https://data-visualization-using-react-js1.vercel.app/">Live demo</a></p></details>
</td>
</tr>
</table>

<details>
<summary><b>🧠 Under the hood: the Augmented Athlete pipeline</b></summary>

```mermaid
flowchart LR
    A[OAK-D Pro Wide<br/>colour + stereo depth] --> B[MediaPipe Pose<br/>body landmarks]
    B --> C[3D joints<br/>Kalman-filtered depth]
    C --> D[Joint trackers<br/>shoulder · elbow · trunk · squat]
    D --> E[Rep segmentation]
    E --> F[Fatigue score<br/>last 3 reps]
    F --> G[Avatar coach<br/>posture · breathing · pacing]
    F --> H[Health bar]
    E --> I[(Per-rep logs)]
```

</details>

## 🛠️ Tech stack

<table align="center">
  <tr><td><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=python,ts,js,java,html,css&theme=dark" alt="Python, TypeScript, JavaScript, Java, HTML, CSS"/></td></tr>
  <tr><td><b>Data &amp; ML</b></td><td><img src="https://skillicons.dev/icons?i=sklearn,opencv,postgres&theme=dark" alt="scikit-learn, OpenCV, PostgreSQL"/></td></tr>
  <tr><td><b>Web &amp; mobile</b></td><td><img src="https://skillicons.dev/icons?i=react,nodejs,flask,spring,firebase,androidstudio&theme=dark" alt="React / React Native, Node.js, Flask, Spring, Firebase, Android Studio"/></td></tr>
  <tr><td><b>Tools</b></td><td><img src="https://skillicons.dev/icons?i=git,docker,vercel,linux&theme=dark" alt="Git, Docker, Vercel, Linux"/></td></tr>
</table>

<picture><source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg"/><img src="assets/footer-dark.svg" width="100%" alt=""/></picture>
