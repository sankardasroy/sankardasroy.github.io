# Jekyll → Astro migration checklist

## Confirmed from the public repository listing

- [ ] `Activities/`
- [ ] `Files/`
- [ ] `Pictures/`
- [ ] `blog/`
- [ ] `ondegrees/`
- [ ] `publications/`
- [ ] `research/`
- [ ] `teaching/`
- [ ] Root `index.html`, `README.md`, and `feed.xml`

## Assets to copy without renaming where possible

- [ ] Profile image referenced by the existing homepage (`Pictures/pic.png`)
- [ ] Current CV PDF and any other downloadable files in `Files/`
- [ ] Research images, project documents, and publication PDFs
- [ ] Any course images, syllabi, or course resources
- [ ] Blog images and attachments

Place copied public assets under `public/`, preserving useful subdirectories. For example:
- `public/Pictures/pic.png`
- `public/Files/<actual-cv-filename>.pdf`

## Content to migrate

- [ ] All research page text and project descriptions
- [ ] Complete publication list (not just the five homepage selections)
- [ ] Teaching page and course history
- [ ] Professional activities, talks, reviewing, and service
- [ ] CV and other degree/biography information
- [ ] All blog posts and their original dates
- [ ] Any additional pages or files discovered in the repository

## Before switching GitHub Pages

- [ ] Compare the new site against every old page
- [ ] Verify every downloadable file and external link
- [ ] Preserve old URL paths or add appropriate redirects
- [ ] Check desktop, tablet, and mobile layouts
- [ ] Run `npm run build` successfully
- [ ] Keep a backup of the original Jekyll branch
