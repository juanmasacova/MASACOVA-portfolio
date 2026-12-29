# MASACOVA — Design Portfolio

The lab pages that used to live here moved to
[MASACOVA-lecture-portfolio](https://github.com/juanmasacova/MASACOVA-lecture-portfolio) (`docs/labs/`).
Git history still holds every old file.

This repo is now the base for an interactive design portfolio: Bauhaus-inspired, Helvetica, big uppercase titles, sharp images.

## Preview locally

```bash
bundle install
bundle exec jekyll serve --source docs --destination _site
```

Open http://127.0.0.1:4000/MASACOVA-portfolio/

## Publish

Push to `main`. `.github/workflows/deploy.yml` builds with Jekyll and deploys to GitHub Pages.

## Structure

```
docs/
├── _config.yml            site title, baseurl, projects collection
├── _layouts/
│   ├── default.html       page shell (header + main + footer)
│   └── project.html       project page template
├── _includes/             header, footer, project card, img (shows a labeled slot until the file exists)
├── _projects/             one file per project (front matter drives the grid)
├── assets/
│   ├── css/style.css      the whole design system
│   └── img/projects/      renders and photos, one folder per project
├── models/                GLB exports from SolidWorks (exploded views go here)
├── index.html             home: name + project grid
├── about/index.html       about + contact placeholder
└── resume/index.html      resume timeline (+ docs/assets/resume.pdf when added)
```

## Add a project

1. Copy `templates/project-template.html` to `docs/_projects/<slug>.html`.
2. Fill the front matter: `title`, `number`, `year`, `discipline`, `summary`, `cover`, `specs`, `gallery`, `record`.
3. Put images in `docs/assets/img/projects/<slug>/`. Until a file exists, the page shows a grey slot with its path.
4. Optional: set `model: /models/<slug>.glb` to reserve the 3D viewer slot. The interactive viewer is not wired up yet.

Projects sort by `number`.

## Images to add

| File | Where it shows |
|---|---|
| `docs/assets/img/about/headshot.jpg` | About |
| `docs/assets/img/projects/uav-aguila/hero.jpg`, `process-1..3.jpg` | UAV AGUILA |
| `docs/assets/img/projects/almond-dispenser/hero.jpg`, `process-1..3.jpg` | Almond Dispenser |
| `docs/assets/img/projects/lamp-1/hero.jpg`, `process-1..3.jpg` | LAMP 1 |
| `docs/assets/img/projects/lamp-2/hero.jpg`, `process-1..3.jpg` | LAMP 2 |
| `docs/assets/resume.pdf` | Resume download |
