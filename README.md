# I-Lin Wang — Personal Academic Website

A static, responsive personal homepage rebuilt from the CV data in
`nsc/C302_261216.docx` (content current to December 2026). No build step, no
dependencies — just plain HTML + one CSS file.

## Files

```
ilin_homepage/
├─ index.html            Home / About (bio, education, appointments, honors,
│                        prospective-student info)
├─ research.html         Research interests + NSC/NSTC & industry grants
├─ publications.html     Journal (30), conference (152), thesis/books
├─ awards.html           Personal honors + student thesis/project awards
├─ students.html         Advising summary + 84 supervised master's theses
├─ cv_zh.html            中文履歷 (Chinese resume; same content as the PDF,
│                        set in the Iansui 芫荽 web font)
├─ css/style.css         All styling (palette inherited from the original
│                        site: grey page, #646464 bars, daffodil yellow)
├─ images/photo.jpg      Profile photo
├─ images/banner.jpg     Daffodil banner from the original site header
├─ files/student_bg1.pdf 新生背景調查表 (background survey for prospective
                         graduate students)
├─ files/I-Lin_Wang_CV.pdf          Full CV (PDF)
├─ files/I-Lin_Wang_Short_CV.pdf    Two-page short CV (PDF)
└─ files/I-Lin_Wang_CV_Chinese.pdf  Two-page Chinese resume (PDF)
```

## Publish to GitHub Pages

1. Create a repo. For your main site use the name `<username>.github.io`;
   for a project site any name works (it will live at
   `https://<username>.github.io/<repo>/`).
2. Copy **everything inside this `ilin_homepage/` folder** into the repo root
   (so that `index.html` sits at the top level of the repo).
3. Commit and push.
4. On GitHub: **Settings → Pages → Build and deployment → Source = Deploy from a
   branch**, pick `main` and `/ (root)`, then **Save**.
5. Your site goes live at the URL shown on that page in a minute or two.

All links are relative, so the site works whether it is served from a user
site (`username.github.io`) or a project subpath.

## Updating content

Text lives directly in the `.html` files — edit and re-push. The list content
was generated from the Word document; if you regenerate it later, the year tags
are auto-derived from the first year in each entry.

