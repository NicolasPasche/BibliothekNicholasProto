# Build a Windows single-file executable (EXE)

This repository includes a GitHub Actions workflow that builds a Windows single-file executable using PyInstaller and uploads it as a workflow artifact.

How it works
- Push to the `main` branch or trigger the workflow manually in the Actions tab.
- The workflow runs on `windows-latest`, installs Python and dependencies, runs PyInstaller with `--onefile --add-data "Data;Data"` and uploads `dist/main.exe` as the artifact `booksearch-windows-exe`.

How you (the repo owner) use it
1. Commit and push these workflow files to your GitHub repository:

```bash
git add .github/workflows/build-windows.yml README.md
git commit -m "Add Windows EXE build workflow and README"
git push origin main
```

2. Open the repository on GitHub, go to the "Actions" tab, select the "Build Windows .exe" workflow and either wait for a push build or click "Run workflow".

3. When the workflow completes, download the artifact named `booksearch-windows-exe` from the workflow run (contains `main.exe`).

Notes and requirements
- The workflow builds on GitHub-hosted Windows runners and produces a real Windows executable; you do not need access to a Windows machine locally.
- The app already includes a PyInstaller-friendly `resource_path()` helper; ensure `Data/booklist.json` is included in the repo.
- If you prefer a different executable name, change the script filename or the `pyinstaller` command in the workflow.

If you want, I can also:
- update `requirements.txt` to include `pyinstaller`, or
- add a small GitHub Actions release step to attach the built exe to a GitHub Release automatically.
