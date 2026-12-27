<!-- AgentSuite:reference:begin -->
Read and follow the shared baseline at `~/GIT/AgentSuite/AGENTS.md` before working here.
If the checkout is elsewhere, locate `AgentSuite/AGENTS.md` beside this repository's main checkout.
The shared `dtp` and `tdtp` definitions, authorization, and installed result apply in every project and worktree; local lane details do not redefine them.
@~/GIT/AgentSuite/AGENTS.md
<!-- AgentSuite:reference:end -->

- A Sublime Text plugin in one file, `WolframMathematicaNotebookViewer.py`: the `notebookview` command runs `wolframscript` on the saved notebook and puts its plain text in a new tab.
- The default branch is `master`.
- The README promises Sublime Text 2 and 3, so code must run on both Python 2.6 and Python 3.3, their plugin hosts.
- `wscriptpath` holds the path to `wolframscript`. The macOS default is in the `(OSX)` settings file; the plain settings file holds a placeholder for other systems.
- `Main.sublime-menu` opens the settings from a package folder named `Wolfram Mathematica Notebook Viewer`, which is not the repository's name; under another folder name that menu item does not find the file.
- The command waits for `wolframscript` to finish and decodes its output as ASCII, so other characters raise an error.
- There are no tests. `python3 -m py_compile WolframMathematicaNotebookViewer.py` checks the syntax; running it needs Sublime Text and Mathematica.
