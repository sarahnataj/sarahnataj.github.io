# Sarah Nataj’s academic website

The site uses GitHub Pages and Jekyll. Each page is a Markdown file. The same layout adds the navigation and profile to every page.

## What to edit

| To update | Open |
| --- | --- |
| Introduction | [index.md](index.md) |
| Research interests | [index.md](index.md) and [research.md](research.md) |
| Preprints, publications or thesis | [research.md](research.md) |
| Talks and presentation links | [talks.md](talks.md) |
| Courses and earlier teaching | [teaching.md](teaching.md) |
| Outreach, workshops, conferences, visits or service | [activities.md](activities.md) |
| Position, emails or profile links in the sidebar | [_layouts/default.html](_layouts/default.html) |
| Portrait | Replace [assets/sarah.jpg](assets/sarah.jpg) with the same filename |
| Downloadable CV | Replace [assets/Sarah-Nataj-CV.pdf](assets/Sarah-Nataj-CV.pdf) with the same filename |
| Colours, fonts or spacing | [assets/style.css](assets/style.css) |

## First publication

1. Review the site and the public CV. Keep personal contact details for referees and any private files outside the repository.
2. In GitHub Desktop, open this repository on `main`. Review the changes, enter a summary such as “Add academic website”, click **Commit to main**, then **Push origin**. If Pages is already enabled, this push can publish the site.
3. Open [Settings → Pages](https://github.com/sarahnataj/sarahnataj.github.io/settings/pages). Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then save.
4. Once the [deployment](https://github.com/sarahnataj/sarahnataj.github.io/actions) succeeds, open [sarahnataj.github.io](https://sarahnataj.github.io/).

## Make a change on GitHub

1. Open a file from the table above in the [GitHub repository](https://github.com/sarahnataj/sarahnataj.github.io). Click the pencil icon.
2. Edit the text below the second `---` line. The lines above it tell Jekyll which layout and address to use.
3. Click **Preview** to check the text. GitHub’s editor shows Markdown without the full website layout.
4. Click **Commit changes**, enter a short summary, then confirm the commit to `main`. GitHub Pages rebuilds the site automatically.

To add a talk, open `talks.md` and add a bullet under the appropriate year. For a new year, add a heading such as `## 2027` above the previous year. The Talks heading links to the GitHub collection.

```markdown
- [Title of my talk](https://example.org/), Workshop name, City, Country, Mar 2027.
```

For a new paper, copy an existing entry in `research.md` and replace its title, link, authors and journal details. Keep the two spaces after the link to start the authors on a new line.

To replace the CV, compile the public LaTeX source on your computer. Open the `assets` folder on GitHub, choose **Add file → Upload files**, upload the new PDF with the same name and commit. Editing a Markdown page does not change the PDF.

See GitHub’s guides to [editing files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files) and [configuring GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
