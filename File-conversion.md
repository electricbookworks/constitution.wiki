Apart from the English language version, we've worked from the official DOJ PDF versions of the constitution.

Our conversion process is a work in progress, but currently:

1. Open PDF in Acrobat Pro
2. Delete prelim and endmatter pages (we'll create those manually later in markdown)
3. Crop pages to remove header and footer
4. Save as Word (.docx)
5. Convert .docx to markdown (.md) with pandoc: 

   * at the command line, navigate to the folder containing the files to convert (using `cd` or in Windows 10, type `powershell` into the address bar of the file explorer when in the relevant folder)
   * Run this command (changing `file` to the name of your file): `pandoc -S -f docx -t markdown file.docx --output=file.md`

6. Save markdown file in relevant language folder as `scrub.md` while you work on it.
7. Clean up markdown manually (in a good code editor like Sublime Text 3 with the MarkdownEditing package installed and its syntax set to MultiMarkdown).

   * [Use regex](https://github.com/electricbookworks/constitution/wiki/Useful-regex) to make quick substitutions

8. Divide into separate files per chapter/schedule/annexure and create prelims, copy-pasting from PDF over a copy of the English-version prelims.
