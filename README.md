# AI & Google Tools Hub

A Windows desktop launcher built with Python and PyQt6. It groups major AI tools, Google AI tools, Google Cloud developer products, and Google Workspace apps in a dark blue interface with search and category filtering.

## Run From Python

```powershell
cd C:\Users\chiaa\ai_google_tools_hub
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

If PowerShell blocks activation, run this in the same terminal first:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## Build A Standalone Windows EXE

```powershell
cd C:\Users\chiaa\ai_google_tools_hub
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m PyInstaller --noconfirm --clean --windowed --onefile --name "AI & Google Tools Hub" main.py
```

The finished app will be here:

```text
C:\Users\chiaa\ai_google_tools_hub\dist\AI & Google Tools Hub.exe
```

You can copy that `.exe` to another Windows computer and run it without installing Python.

## One-Command Build

You can also run:

```powershell
cd C:\Users\chiaa\ai_google_tools_hub
powershell -ExecutionPolicy Bypass -File .\build_exe.ps1
```
