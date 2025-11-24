# Previewing this project locally

This is a tiny static site with a single entrypoint: `index.html` at the repository root.

Quick ways to preview in VS Code (Windows / PowerShell):

- **Open in your default browser (quick):**

```powershell
Start-Process .\index.html
```

- **Using VS Code Live Server extension (recommended for iterative edits):**
  - Install the `Live Server` extension in VS Code.
  - Right-click `index.html` → `Open with Live Server`.

- **Run a simple HTTP server (if you have Python):**

```powershell
python -m http.server 5173
# then open http://localhost:5173 in your browser
```

VS Code helper configurations are included under `.vscode/`: a `task` to open `index.html` and a `launch` configuration to open it with the built-in Chrome debugger.

If you want a different preview workflow, tell me which browser or server you'd like and I can add it.
