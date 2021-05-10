## Problem
Zettlr does not provide direct export to InCopy `.icml` (yet), but we want to export all references and the bibliography properly without using `.docx` which cannot automatically update.

## Solution
1. Export `.md` from **zettlr** to `.tex` 
2. convert the `.tex` to `.icml` using **pandoc** in the command line: `$ pandoc -s -f latex -t icml -o master-text.icml master-text.tex`
3. place the _InCopy_ file in a text frame in InDesign.

### Corrections 
Correct spelling mistakes, line breaks, double spaces etc. in the `master-text.md`. Then, repeat steps one and two and refresh the `.icml` in the InDesign _links_ pane to update.


## Automation
- [ ] How to automate this?