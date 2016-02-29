Apart from the English language version, we've worked from the official DOJ PDF versions of the constitution.

Our conversion process is a work in progress, but currently:

1. Open PDF in Acrobat Pro
2. Delete prelim and endmatter pages (we'll create those manually later in markdown)
3. Crop pages to remove header and footer
4. Save as Word (.docx)
5. Convert .docx to markdown (.md) with pandoc: `pandoc -S -f docx -t markdown file.docx --output=file.md`
6. Clean up markdown manually (in a good code editor like Sublime Text 3 with the MarkdownEditing package installed and its syntax set to MultiMarkdown).
   * [Use regex](https://github.com/electricbookworks/constitution/wiki/Useful-regex) to make quick substitutions
