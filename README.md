# rogersmukiibi.com

The source of my personal site: research, projects, community work, blog posts and tutorials. It is plain HTML, CSS and JavaScript, with no framework and no build step, and GitHub Pages serves it at [rogersmukiibi.com](https://rogersmukiibi.com).

## Pages

| File | What it shows |
|---|---|
| `index.html` | Home: short bio, latest research and the newest blog post |
| `research.html` | Publications and research projects |
| `projects.html` | Projects, grouped by status |
| `community.html` | Volunteering, memberships and awards |
| `blog.html` | Every blog post |
| `tutorials.html` | Tutorials, with a link to the learning notes |
| `learning.html` | Learning notes |
| `post.html` | One post or note, chosen by `?id=<file name without .md>` |
| `life-clock.html`, `calculate-yours.html` | A life clock, and one for your own dates |

## Code

| File | What it does |
|---|---|
| `script.js` | Dark mode, the Effects button, the Markdown parser, posts and the life clock |
| `backdrop.js` | The animated Bloch sphere background |
| `transition.js` | The transitions between pages |
| `styles.css` | All styles |
| `assets/` | CV, portfolio PDF and favicons |
| `CNAME`, `.nojekyll` | The custom domain, and a switch that stops GitHub Pages running Jekyll |

Every page repeats the same navigation, so a new page has to be added to each one, and to the navigation in `script.js` that post pages use.

Pages load the script as `script.js?v=<date>`. Change that date in every page when `script.js` changes, so browsers fetch the new version.

## Posts

Each post is a Markdown file in `posts/`. `posts/posts.json` is the index the pages load, with one entry per post:

```json
{
  "id": "file name without .md",
  "title": "Post title",
  "date": "YYYY-MM-DD",
  "excerpt": "One or two sentences",
  "type": "blog"
}
```

`type` is `blog` for `blog.html` or `learning` for `learning.html`. A post that is not in the index does not appear on the site.

The details of a post sit in a block between two `---` lines, which the site hides:

```markdown
---
**Title**: Post title
**Date**: YYYY-MM-DD
**Type**: blog
**Status**: post
---
```

## Run it locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening the files directly does not work for posts, because browsers block pages opened from disk from loading other files.

## License

MIT
