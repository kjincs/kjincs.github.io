# kjincs.github.io

## Updating the website after changing the CV

Keep `master_cv.docx` in a private folder outside this public repository.
After replacing the copy beside the repository folder, run:

```bash
make cv-check
```

This creates `CV_WEBSITE_DIFF.md` with numbered review candidates. It does not
edit the website. To use a private synced folder, run
`make cv-check CV="/path/to/private/master_cv.docx"`. Follow
[UPDATE_WEBSITE.md](UPDATE_WEBSITE.md) to review website changes and replace
the public PDF.
