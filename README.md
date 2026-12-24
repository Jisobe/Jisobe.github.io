<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/banner-dark.svg">
  <img src="./images/banner-light.svg" width="100%" alt="Jennifer Isobe. From reactor plants to machine learning systems.">
</picture>

# jenisobetech.com

The source for my portfolio site, **[www.jenisobetech.com](https://www.jenisobetech.com)**: who I am, the projects I'm proudest of, and where I'm headed next.

![HTML](https://img.shields.io/badge/HTML-single_page-0F172A?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-light_and_dark-0F766E?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-10B981?logo=javascript&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/hosted_on-GitHub_Pages-0B0F19?logo=github&logoColor=white)

## What's on the site

- **A sticky header** with section links, which folds into a menu button on phones.
- **A dice tray you can play with.** Roll five dice, keep the ones you like, and the page scores the roll and shows the expected best score for your next roll. It's a browser sketch of [RollCall](https://github.com/Jisobe/RollCall), my computer vision project that reads photos of real dice.
- **At-a-glance stats** that count up as they scroll into view.
- **Where I do my best work:** quantitative software, systems and software engineering, and ML/AI engineering.
- **A project carousel.** Step through it with the arrows, the project chips, the arrow keys or a swipe. Each card has a short write-up, the key numbers as chips or bars, and an image from its repo:

  | Project | Repo |
  | --- | --- |
  | Network fault diagnosis (ML + RAG) | [net_detect](https://github.com/Jisobe/net_detect) |
  | RollCall dice reader | [RollCall](https://github.com/Jisobe/RollCall) |
  | QuestLog board game platform (team) | [CS598-Project](https://github.com/CS598SeniorDesign/CS598-Project) |
  | Admissions chatbot (RAG) | [data-science-ml-genai](https://github.com/Jisobe/data-science-ml-genai) |
  | Visual quality inspection (team) | [visual_quality_inspection](https://github.com/CS-770-Group-Project/visual_quality_inspection) |
  | Fish species classifier | [computer_vision](https://github.com/Jisobe/computer_vision) |
  | HealthChart clinical charting app | [health-chart](https://github.com/Jisobe/health-chart) |
  | Mybrary home library catalog | [mybrary](https://github.com/Jisobe/mybrary) |

- **Notes and roadmap:** cards linking to my [notes site](https://www.jenisobetech.com/notes/) ([repo](https://github.com/Jisobe/notes)) and [project roadmap](https://www.jenisobetech.com/projects/) ([repo](https://github.com/Jisobe/projects)). Both are [Zensical](https://zensical.org) sites in their own repos, styled to match, and GitHub Pages serves them under this domain.
- **Working down the stack:** where I work today, and the layers I'm learning, from applications down to silicon.
- **Background:** six years on Navy reactor plants, Code Platoon, cybersecurity team lead, my role as Onsite Lead Software Engineer at Kansas Fiber Network, Textron Aviation and Wichita State.
- **Resume:** view either PDF in a new tab or download it, the one-page resume or the full CV.
- **A contact bubble** in the corner that opens my email (with a copy button), LinkedIn and resume.

## How it's built

The whole site is one hand-written `index.html` with inline CSS and JavaScript. There's no framework or build step, so what's in this repo is exactly what's served.

- **Palette:** slate white `#F8FAFC`, navy `#0F172A` and deep teal `#0F766E` in light mode; obsidian `#0B0F19` and emerald `#10B981` in dark mode.
- **Light and dark mode** follow your system setting, and the toggle remembers your choice.
- **Small touches:** cards lift on hover, images zoom slightly, dice wobble and the nav underlines the section you're reading. External links open in a new tab.
- **Accessible by default:** keyboard focus outlines, ARIA labels on the interactive pieces, and no animation when your system asks for reduced motion. Without JavaScript, all content still shows.
- **Fonts:** [Barlow and Barlow Condensed](https://fontsource.org/fonts/barlow), loaded from jsDelivr.

```text
Jisobe.github.io/
├── index.html              # the entire site
├── banner-light.svg        # README banner, light theme
├── banner-dark.svg         # README banner, dark theme
├── images/linkedin-cover.* # LinkedIn cover, also the link preview image
├── images/projects/        # project screenshots and figures, plus the QuestLog logo
├── docs/                   # resume PDFs: one-page resume and full CV
└── CNAME                   # custom domain: www.jenisobetech.com
```

## Run it locally

```bash
git clone https://github.com/Jisobe/Jisobe.github.io.git
cd Jisobe.github.io
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` straight from disk works too.

## Deployment

GitHub Pages serves the `main` branch of this repo, and the `CNAME` file points it at `www.jenisobetech.com`. Every push to `main` goes live within a minute or two.

## Get in touch

[Email](mailto:jennifer.isobe@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jennifer-isobe) · [GitHub](https://github.com/Jisobe)
