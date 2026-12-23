<div align="center">

# Adithya Girish · Portfolio

**My personal site: projects, research and skills, built from scratch with plain HTML, CSS and JavaScript.**

[![Live site](https://img.shields.io/badge/live-adithyagirishportfolio.vercel.app-000000?logo=vercel&logoColor=white)](https://adithyagirishportfolio.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No build step](https://img.shields.io/badge/build%20step-none-2EA44F)

**[→ Visit the live site](https://adithyagirishportfolio.vercel.app)**

</div>

[![The portfolio home page: the light intro shifts to a dark projects list as you scroll](docs/images/portfolio.png)](https://adithyagirishportfolio.vercel.app)

<sub>In the default "auto" theme, the page shifts from light to dark as you scroll past the intro.</sub>

## What's on it

- **Projects**, each with its own case-study page: the problem, the approach, the results, the stack and links to code and reports. They cover graph-based anti-money-laundering detection, a multi-tenant retail operations platform, Skillora (an AI skill-gap predictor), a clickstream purchase-intelligence dashboard and uplift-based email campaign targeting.
- **Research.** *Ten-Year Cardiovascular Risk Prediction* (Framingham Heart Study), presented at SCEECS'26, IEEE MANIT Student Branch, and [published on IEEE Xplore](https://ieeexplore.ieee.org/document/11429704).
- **Skills, certifications and areas of interest**: SAP Certified Data Analyst (SAP Analytics Cloud), GitHub Copilot (Microsoft) and NPTEL Introduction to Machine Learning.

## How it's built

No framework and no build step. Three files do the work:

| File | Role |
| --- | --- |
| [`data.js`](data.js) | **All the content**: profile, projects, publications, interests, skills and certifications. Editing this one file updates the whole site |
| [`main.js`](main.js) | Renders the pages from `data.js` and runs the interactions |
| [`style.css`](style.css) | All styling |

Small details that took real work:

- **A scroll-driven theme.** In auto mode, colours blend from light to dark in the OKLab colour space as you scroll. Text switches at the midpoint, so it never fades into a grey that matches the background. Light, dark or auto is remembered between visits.
- **One template, every project.** `project.html?p=<slug>` builds each case-study page from the matching entry in `data.js`.
- **Motion that respects your settings.** Smooth scrolling (Lenis) and on-scroll animations are switched off for visitors who prefer reduced motion. A side rail shows which section you're in.
- **Fast by default.** Static files only, deployed on Vercel.

## Run it locally

```bash
git clone https://github.com/adithyag11/Portfolio.git && cd Portfolio
python3 -m http.server 8000      # then open http://localhost:8000
```

To add a project, add an entry to `window.PROJECTS` in `data.js`. Set `demo` or `report` to a URL to show those buttons, `""` to show "soon", or `null` to hide them.

## Contact

**Adithya Girish**, B.Tech Computer Science (AI/ML), SRM Institute of Science and Technology. Open to software, data analysis and business analyst roles.

[LinkedIn](https://linkedin.com/in/adithya-girish-372109337) · [GitHub](https://github.com/adithyag11) · [Email](mailto:adithyagirish52@gmail.com)
