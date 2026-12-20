# Update the website from your CV

Keep `master_cv.docx` in a private folder outside this public repository. Use a
private synced folder if you work on more than one computer. The website links
to `cv/KevinJin_CV.pdf`, the public copy at a stable URL.

1. Pull the latest website version on the computer you are using. Replace the
   private Word file with your latest CV.
2. Open the website checkout in Codex and ask:

   > Compare my latest private Word CV with the website. Show me numbered
   > suggestions and wait for my approval before editing any pages.

   Give Codex the file path. If the Word file is next to the repository folder,
   run `make cv-check` from the checkout. For another location, run:

   ```bash
   make cv-check CV="/path/to/private/master_cv.docx"
   ```

3. Review `CV_WEBSITE_DIFF.md`. The local report is ignored by Git. Its
   approximate matches are candidates for review. `C##` points to content in
   the CV and `W##` points to content on the site. Keep intentional differences,
   including the selected-publications list, the omitted Honors College Research
   Grant, and the year-free NSF REU Fellowship entry.
4. Tell Codex which items to apply. If you also want to refresh the public CV,
   ask for a PDF export of the private Word file and review it with the local
   webpage preview. In Word, export the **Document** without markup or comments
   and save the approved PDF as `cv/KevinJin_CV.pdf`.
5. When the preview and PDF look right, ask Codex to commit and push the approved
   files. GitHub Pages will serve the updated PDF at the same URL.

A new computer only needs the website checkout and access to your private Word
file. The report and editable CV stay out of commits. Before publishing the PDF,
review it for any information you want to keep private.
