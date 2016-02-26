When converting PDF text to markdown, you can speed up the process with regex search-and-replace.

### Replace numbering with `ol` markdown

Do these manually, not globally, because they will include false matches (e.g. when (b) appears in running text)

1. Turn `(2)`, `(3)` etc. into `1. `:
  * Search: `\n\(\d+\)\s`
  * Replace: `\n1\.\t`
2. Turn `(a)`, `(b)` etc. into `  1.  ` (one-tab indent; note it doesn't catch (i), which might be the roman numeral not the letter and must be marked up manually):
  * Search: `\n\([a-h,j-z]\)\s`
  * Replace: `\n\t1\.\t`
3. Turn `(i)`, `(ii)` etc into `    1.  ` (two-tab indent):
  * Search: `\n\([i]+\)\s`
  * Replace: `\n\t\t1\.\t`
