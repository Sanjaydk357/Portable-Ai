# ⚡ Portable-AI

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Runtime](https://img.shields.io/badge/runtime-Ollama-purple.svg)](https://ollama.com/)
[![Coding
Agent](https://img.shields.io/badge/coding%20agent-Aider-orange.svg)](https://aider.chat/)

**A portable, locally hosted AI and coding workstation designed to run
from an external SSD on Windows.**

Portable-AI brings together [Ollama](https://ollama.com/) for local
model inference, [Aider](https://aider.chat/) for AI-assisted coding,
and a lightweight [Streamlit](https://streamlit.io/) chat interface.
Models, tools, and project files can be stored on the external drive so
the environment can be moved between compatible Windows PCs.

> \[!IMPORTANT\] "Portable" does not mean universally compatible or
> guaranteed to be air-gapped. You must prepare the drive, download the
> runtime and models, and test it on the target hardware. GPU
> acceleration requires compatible drivers and hardware on the host.
> Windows security policies may block executables launched from
> removable media; this project does not bypass AppLocker, WDAC, Device
> Guard, or other organizational controls.

## Features

-   **Local inference:** Run downloaded language models through Ollama
    without sending prompts to a hosted model provider.
-   **AI coding assistant:** Use Aider to inspect and edit a local Git
    repository.
-   **Browser chat interface:** Use a local Streamlit web app with model
    selection and text-file attachment.
-   **Drive-relative launchers:** Batch files use `%~dp0` so they can
    locate project files after the drive letter changes.
-   **Portable toolchain:** Keep Python and PortableGit alongside the
    application.
-   **Offline after preparation:** Once binaries, Python packages, and
    model files are present, core workflows can run without internet
    access.

## Contents

-   [How it works](#how-it-works)
-   [Directory layout](#directory-layout)
-   [Requirements](#requirements)
-   [Prepare the external SSD](#prepare-the-external-ssd)
-   [One-time setup](#one-time-setup)
    -   [1. Prepare Ollama](#1-prepare-ollama)
    -   [2. Download models](#2-download-models)
    -   [3. Prepare PortableGit and
        Python](#3-prepare-portablegit-and-python)
    -   [4. Install Python packages](#4-install-python-packages)
    -   [5. Create the launcher scripts](#5-create-the-launcher-scripts)
-   [Daily usage](#daily-usage)
-   [Model management](#model-management)
-   [Offline and privacy notes](#offline-and-privacy-notes)
-   [Troubleshooting](#troubleshooting)
-   [Known limitations](#known-limitations)
-   [License](#license)

## How it works

  Component   Purpose                              Local address / location
  ----------- ------------------------------------ --------------------------
  Ollama      Hosts and runs local models          `http://127.0.0.1:11434`
  Aider       AI-assisted coding in a repository   Terminal
  Streamlit   Browser-based chat interface         `http://localhost:8501`
  Models      Model manifests and weight blobs     `models/`
  Workspace   Default location for projects        `workspace/`

The Ollama server listens on the loopback interface (`127.0.0.1`), so
its API is intended to be accessible only from the local machine. The
Streamlit app should also remain bound to localhost unless you
deliberately configure and secure network access.

## Directory layout

Create a folder named `Portable-Ai` at the root of the external drive.
The example below assumes the drive is currently mounted as `E:`; the
launchers themselves use relative paths.

``` text
[External SSD]
└── Portable-Ai/
    ├── engine/
    │   ├── ollama.exe
    │   └── ...                 # Ollama runtime files and libraries
    ├── models/
    │   ├── blobs/
    │   └── manifests/
    ├── python/
    │   ├── python.exe
    │   ├── Lib/
    │   └── Scripts/
    ├── git/
    │   ├── bin/
    │   ├── cmd/
    │   └── usr/
    ├── workspace/
    ├── webui_data/
    ├── app.py
    ├── start_ollama.bat
    ├── start_aider.bat
    ├── start_lightweight_ui.bat
    └── download_model.bat
```

The exact contents of `engine/`, `python/`, and `git/` depend on the
release packages you download. Keep the directory names consistent with
the launchers below.

## Requirements

### Hardware

-   Windows 10 or Windows 11, 64-bit.
-   External SSD recommended; USB 3.x or faster is strongly recommended.
-   At least **64 GB of free space** for a modest setup. More space is
    needed for additional or larger models.
-   Sufficient system RAM and, optionally, a supported GPU and driver.

Model memory requirements vary by model, quantization, context length,
and runtime overhead. A 7B/8B model may need substantially more memory
than its compressed file size suggests. CPU-only inference is possible
but can be slow.

### File system

Format the external drive as **NTFS** or **exFAT**.

> \[!WARNING\] FAT32 has a maximum individual file size of 4 GB. Large
> model files can exceed this limit, causing downloads or copies to
> fail.

To inspect a drive's file-system format, open Command Prompt and run:

``` cmd
fsutil fsinfo volumeinfo E:
```

Replace `E:` with the drive letter currently assigned to your SSD.

### Software and downloads

Prepare the following on a PC with internet access:

-   Ollama for Windows: <https://ollama.com/download>
-   PortableGit: <https://git-scm.com/download/win>
-   WinPython (64-bit): <https://winpython.github.io/>
-   Aider: <https://aider.chat/>
-   Streamlit: <https://streamlit.io/>

Use trusted official download sources. Package versions and folder names
can change, so verify the extracted layout before continuing.

## Prepare the external SSD

1.  Format the SSD as NTFS or exFAT.
2.  Create the root folder `Portable-Ai`.
3.  Create these folders:

``` cmd
mkdir E:\Portable-Ai\engine
mkdir E:\Portable-Ai\models
mkdir E:\Portable-Ai\python
mkdir E:\Portable-Ai\git
mkdir E:\Portable-Ai\workspace
mkdir E:\Portable-Ai\webui_data
```

4.  Replace `E:` in the setup commands with the drive letter assigned to
    your SSD.

## One-time setup

Complete these steps while connected to the internet. After the required
files, packages, and models have been downloaded and tested, the core
workflows can be used offline.

### 1. Prepare Ollama

Install Ollama on the preparation PC using the official Windows
installer. Then copy its installed program directory to the external
drive.

For a typical per-user installation, the source directory is:

``` text
%LOCALAPPDATA%\Programs\Ollama
```

Example copy command:

``` cmd
xcopy "%LOCALAPPDATA%\Programs\Ollama" "E:\Portable-Ai\engine\" /E /H /C /I /Y
```

Verify that this file exists:

``` text
E:\Portable-Ai\engine\ollama.exe
```

The installed directory layout may vary by Ollama version. If
`ollama.exe` is not at that path, adjust the launcher to match the
actual extracted layout. Copying the program directory does not
guarantee that every GPU runtime or driver dependency is portable.

### 2. Download models

Start an Ollama server using the model directory on the SSD. In the
first Command Prompt:

``` cmd
set OLLAMA_MODELS=E:\Portable-Ai\models
set OLLAMA_HOST=127.0.0.1:11434
set OLLAMA_NO_CLOUD=1
E:\Portable-Ai\engine\ollama.exe serve
```

Keep that window open. In a second Command Prompt, set the same model
directory and pull the models you want:

``` cmd
set OLLAMA_MODELS=E:\Portable-Ai\models
set OLLAMA_HOST=127.0.0.1:11434
set OLLAMA_NO_CLOUD=1

ollama pull qwen2.5-coder:7b
ollama pull qwen2.5-coder:3b
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

If `ollama` is not on the preparation PC's PATH, use the full executable
path for each command:

``` cmd
E:\Portable-Ai\engine\ollama.exe pull qwen2.5-coder:7b
```

These are example model tags, not mandatory dependencies. Confirm that
each tag is available in the Ollama library before downloading. Model
sizes and hardware requirements vary.

Check that the models are installed:

``` cmd
E:\Portable-Ai\engine\ollama.exe list
```

### 3. Prepare PortableGit and Python

#### PortableGit

Download the 64-bit PortableGit package from the official Git for
Windows download page. Extract it so that the resulting directory
structure is available under:

``` text
E:\Portable-Ai\git\
```

The launcher expects paths such as `git\cmd`, `git\bin`, and
`git\usr\bin` to exist.

#### WinPython

Download a 64-bit WinPython build compatible with your target Windows
systems. Extract it to a temporary folder, then locate the directory
containing `python.exe`.

Place that Python environment at:

``` text
E:\Portable-Ai\python\
```

The final path must contain:

``` text
E:\Portable-Ai\python\python.exe
E:\Portable-Ai\python\Scripts\
```

WinPython package layouts vary between releases. Do not assume the
extracted folder is literally named `WPy64-...`; inspect it and move the
correct Python directory into place.

Verify Python:

``` cmd
E:\Portable-Ai\python\python.exe --version
```

### 4. Install Python packages

Install Aider and the Streamlit dependencies into the portable Python
environment:

``` cmd
E:\Portable-Ai\python\python.exe -m pip install --upgrade pip
E:\Portable-Ai\python\python.exe -m pip install aider-chat streamlit requests
```

Verify the packages:

``` cmd
E:\Portable-Ai\python\python.exe -m aider --version
E:\Portable-Ai\python\python.exe -m streamlit --version
```

For a genuinely offline deployment, retain the required Python package
wheels and dependencies or prepare and test the environment before
disconnecting from the internet. A normal `pip install` may contact
package indexes.

### 5. Create the launcher scripts

Create the following files in the `Portable-Ai` root directory.

#### `start_ollama.bat`

Starts the local Ollama server and stores model data on the external
drive.

``` bat
@echo off
title Portable Ollama Offline Server
cd /d "%~dp0"

set "OLLAMA_MODELS=%~dp0models"
set "OLLAMA_HOST=127.0.0.1:11434"
set "OLLAMA_NO_CLOUD=1"
set "OLLAMA_KEEP_ALIVE=20m"

echo ================================================
echo       PORTABLE OLLAMA LOCAL SERVER
echo ================================================
echo Drive folder : %~dp0
echo Models path  : %OLLAMA_MODELS%
echo API          : http://127.0.0.1:11434
echo.

if not exist "%~dp0engine\ollama.exe" (
    echo ERROR: engine\ollama.exe was not found.
    pause
    exit /b 1
)

"%~dp0engine\ollama.exe" serve

echo.
echo Ollama server stopped.
pause
```

This launcher intentionally does not terminate every process named
`ollama.exe`. Killing processes by executable name can close an
unrelated Ollama instance belonging to the host user. If port `11434` is
already occupied, stop the intended process or configure a different
port consistently.

#### `start_aider.bat`

Starts Aider in the workspace or in a folder dragged onto the batch
file.

``` bat
@echo off
title Portable AI Assistant - Aider
cd /d "%~dp0"

set "PATH=%~dp0git\cmd;%~dp0git\bin;%~dp0git\usr\bin;%~dp0python;%~dp0python\Scripts;%PATH%"
set "OLLAMA_API_BASE=http://127.0.0.1:11434"
set "AIDER_CHECK_UPDATE=false"
set "AIDER_ANALYTICS=false"

if not exist "%~dp0python\python.exe" (
    echo ERROR: Portable Python was not found.
    pause
    exit /b 1
)

if not exist "%~dp0git\cmd\git.exe" (
    echo ERROR: PortableGit was not found.
    pause
    exit /b 1
)

echo ================================================
echo          PORTABLE AI CODING AGENT
echo ================================================
echo Select a model:
echo   [1] Qwen 2.5 Coder 7B
echo   [2] Qwen 2.5 Coder 3B
echo.
set /p "choice=Enter choice [1 or 2] (default 1): "

set "MODEL_NAME=ollama/qwen2.5-coder:7b"
if "%choice%"=="2" set "MODEL_NAME=ollama/qwen2.5-coder:3b"

if not "%~1"=="" (
    if exist "%~1\" (
        cd /d "%~1"
    ) else (
        echo WARNING: The supplied folder was not found.
    )
) else (
    if exist "%~dp0workspace\" (
        cd /d "%~dp0workspace"
    )
)

echo.
echo Starting %MODEL_NAME%...
echo Working directory: %CD%
echo.

"%~dp0python\python.exe" -m aider --model "%MODEL_NAME%" --no-check-update --no-analytics

pause
```

Aider requires a Git repository for many of its normal workflows.
Initialize or open a repository before using it:

``` cmd
git init
```

Aider's supported model names and Ollama integration can change between
releases. If the selected model is not recognized, check the current
Aider documentation.

#### `app.py`

A minimal Streamlit chat interface that sends chat requests to the local
Ollama API. It supports one uploaded text/code file as additional
context.

``` python
import json

import requests
import streamlit as st

st.set_page_config(
    page_title="Portable AI",
    page_icon="⚡",
    layout="wide",
)

OLLAMA_API = "http://127.0.0.1:11434"
REQUEST_TIMEOUT = (5, 600)


@st.cache_data(ttl=30)
def get_models():
    try:
        response = requests.get(
            f"{OLLAMA_API}/api/tags",
            timeout=5,
        )
        response.raise_for_status()
        return [
            model["name"]
            for model in response.json().get("models", [])
        ]
    except requests.RequestException:
        return []


st.sidebar.title("⚙️ AI Configuration")

models = get_models()

if not models:
    st.sidebar.error(
        "Ollama was not detected. Start start_ollama.bat first."
    )
    selected_model = None
else:
    selected_model = st.sidebar.selectbox(
        "Active model",
        models,
    )

uploaded_file = st.sidebar.file_uploader(
    "📎 Attach a text or code file",
    type=[
        "txt", "py", "js", "ts", "html", "css",
        "json", "md", "csv", "sql", "yaml", "yml",
    ],
)

file_context = ""
if uploaded_file is not None:
    try:
        file_context = uploaded_file.getvalue().decode("utf-8")
        st.sidebar.success(f"Loaded: {uploaded_file.name}")
    except UnicodeDecodeError:
        st.sidebar.error("The uploaded file is not valid UTF-8 text.")

if st.sidebar.button("🧹 Clear chat history"):
    st.session_state.messages = []
    st.rerun()

st.title("⚡ Portable Offline AI")
st.caption("Local chat powered by Ollama")

if "messages" not in st.session_state:
    st.session_state.messages = []

for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

prompt = st.chat_input("Enter your prompt...")

if prompt:
    st.session_state.messages.append(
        {"role": "user", "content": prompt}
    )

    with st.chat_message("user"):
        st.markdown(prompt)

    if not selected_model:
        st.error("No Ollama model is available. Start the server and install a model.")
    else:
        api_messages = []

        if file_context:
            api_messages.append(
                {
                    "role": "system",
                    "content": (
                        f"Use the following uploaded file as context. "
                        f"Filename: {uploaded_file.name}\n\n"
                        f"```text\n{file_context}\n```"
                    ),
                }
            )

        api_messages.extend(st.session_state.messages)

        payload = {
            "model": selected_model,
            "messages": api_messages,
            "stream": True,
        }

        with st.chat_message("assistant"):
            response_placeholder = st.empty()
            full_response = ""

            try:
                with requests.post(
                    f"{OLLAMA_API}/api/chat",
                    json=payload,
                    stream=True,
                    timeout=REQUEST_TIMEOUT,
                ) as response:
                    response.raise_for_status()

                    for line in response.iter_lines():
                        if not line:
                            continue

                        chunk = json.loads(line.decode("utf-8"))
                        full_response += (
                            chunk.get("message", {}).get("content", "")
                        )
                        response_placeholder.markdown(
                            full_response + "▌"
                        )

                response_placeholder.markdown(full_response)

            except requests.RequestException as error:
                full_response = f"Ollama request failed: {error}"
                response_placeholder.error(full_response)
            except (json.JSONDecodeError, KeyError) as error:
                full_response = f"Could not read Ollama response: {error}"
                response_placeholder.error(full_response)

        st.session_state.messages.append(
            {"role": "assistant", "content": full_response}
        )
```

The uploaded file is included as context with each new prompt while it
remains selected. This example is intended for small, text-based files;
it is not a document parser, repository indexer, or retrieval-augmented
generation (RAG) system.

#### `start_lightweight_ui.bat`

Starts the browser interface on localhost.

``` bat
@echo off
title Portable AI Web Chat
cd /d "%~dp0"

if not exist "%~dp0python\python.exe" (
    echo ERROR: Portable Python was not found.
    pause
    exit /b 1
)

if not exist "%~dp0app.py" (
    echo ERROR: app.py was not found.
    pause
    exit /b 1
)

"%~dp0python\python.exe" -m streamlit run "%~dp0app.py" --server.address 127.0.0.1 --server.port 8501

pause
```

Open <http://127.0.0.1:8501> in your browser if it does not open
automatically.

#### `download_model.bat`

Downloads a model into the SSD's Ollama model directory. Start the
Ollama server first.

``` bat
@echo off
title Portable Model Downloader
cd /d "%~dp0"

set "OLLAMA_MODELS=%~dp0models"
set "OLLAMA_HOST=127.0.0.1:11434"
set "OLLAMA_NO_CLOUD=1"

if not exist "%~dp0engine\ollama.exe" (
    echo ERROR: engine\ollama.exe was not found.
    pause
    exit /b 1
)

echo ================================================
echo          PORTABLE MODEL DOWNLOADER
echo ================================================
echo Make sure start_ollama.bat is running.
echo.
set /p "model_name=Enter model tag (example: qwen2.5-coder:7b): "

if "%model_name%"=="" (
    echo No model tag entered.
    pause
    exit /b 1
)

echo.
echo Pulling %model_name%...
"%~dp0engine\ollama.exe" pull "%model_name%"

echo.
echo Installed models:
"%~dp0engine\ollama.exe" list

pause
```

## Daily usage

### 1. Start the local model server

Double-click:

``` text
start_ollama.bat
```

Keep the server window open while using Aider or the browser interface.

### 2. Use Aider in a terminal

Double-click:

``` text
start_aider.bat
```

Choose a model when prompted. To target a specific project, drag its
folder onto `start_aider.bat`.

Common Aider commands include:

  Command            Purpose
  ------------------ -------------------------------------
  `/add <file>`      Add a file to the chat context
  `/drop <file>`     Remove a file from the chat context
  `/tokens`          Show token usage
  `/undo`            Undo the last Aider commit
  `/run <command>`   Run a shell command
  `/exit`            Exit Aider

Review proposed changes and Git diffs before accepting or committing
important work.

### 3. Use the browser chat interface

Double-click:

``` text
start_lightweight_ui.bat
```

Open <http://127.0.0.1:8501>.

Select an installed model, optionally attach a supported text/code file,
and enter a prompt.

### 4. Target a project with drag and drop

Drag a project folder from Windows Explorer onto `start_aider.bat`. The
launcher changes into that folder before starting Aider.

The target folder should be a Git repository. If it is not already one,
initialize it with `git init` after reviewing the folder contents.

## Model management

### Example models

The following are examples only. Check the Ollama library for current
tags, availability, license terms, and hardware requirements.

  -----------------------------------------------------------------------
  Model                               Typical use
  ----------------------------------- -----------------------------------
  `qwen2.5-coder:7b`                  Coding, refactoring, and debugging

  `qwen2.5-coder:3b`                  Smaller coding workload and
                                      lower-memory systems

  `llama3.2:3b`                       General chat and summarization

  `nomic-embed-text`                  Text embeddings for applications
                                      that implement retrieval
  -----------------------------------------------------------------------

Download a model while connected to the internet:

``` cmd
E:\Portable-Ai\engine\ollama.exe pull qwen2.5-coder:7b
```

List locally available models:

``` cmd
E:\Portable-Ai\engine\ollama.exe list
```

Remove a model you no longer need:

``` cmd
E:\Portable-Ai\engine\ollama.exe rm qwen2.5-coder:3b
```

### Import a custom GGUF model

1.  Place the `.gguf` file in the `models` directory, or another
    location on the SSD.
2.  Create a text file named `Modelfile` containing a path to the model:

``` text
FROM ./my-custom-model.gguf
```

3.  Run the create command from the directory containing the GGUF file
    and Modelfile, or use an appropriate absolute path:

``` cmd
E:\Portable-Ai\engine\ollama.exe create my-custom-model -f E:\Portable-Ai\models\Modelfile
```

4.  Confirm that the model appears:

``` cmd
E:\Portable-Ai\engine\ollama.exe list
```

Use only model files you are authorized to use, and review their
licenses.

## Offline and privacy notes

-   Ollama runs inference locally using models already downloaded to the
    machine or drive.
-   Set `OLLAMA_NO_CLOUD=1` in the server environment to disable Ollama
    cloud features where supported by the installed version.
-   Keep the API bound to `127.0.0.1`; do not expose it to a public or
    untrusted network.
-   The Streamlit app in this README binds to localhost.
-   Aider and Python packages may check for updates or use network
    services unless configured otherwise. The launch script disables
    Aider update checks and analytics, but you should verify the
    behavior of the installed versions.
-   To operate offline, download all models and Python dependencies in
    advance and test with the network disconnected.
-   Do not use untrusted models, Python packages, repositories, or
    scripts. Local execution does not make untrusted code safe.

## Troubleshooting

  ----------------------------------------------------------------------------------------
  Problem                 Possible cause          What to check
  ----------------------- ----------------------- ----------------------------------------
  `ollama.exe` not found  Incorrect folder layout Confirm `engine\ollama.exe` exists

  No models appear        Wrong model directory   Check `OLLAMA_MODELS` and run
                          or server not running   `ollama list`

  Port `11434` is already Another Ollama server   Stop the intended server or configure a
  in use                  is running              different port consistently

  Aider cannot connect    Ollama server is        Confirm `http://127.0.0.1:11434` is
                          stopped or API base is  reachable locally
                          incorrect               

  Aider cannot edit files Git missing or project  Check PortableGit and initialize the
                          is not a repository     project with `git init`

  Python package missing  Package was installed   Install using
                          into a different Python `Portable-Ai\python\python.exe -m pip`

  Model download fails    Network, storage, or    Check internet access, free space, and
                          file-system issue       NTFS/exFAT format

  GPU is not used         Missing or incompatible Check GPU compatibility and the host's
                          host driver/runtime     installed drivers

  Windows blocks          AppLocker, WDAC,        Contact the device administrator; do not
  execution               antivirus, or other     attempt to bypass organizational
                          policy                  controls
  ----------------------------------------------------------------------------------------

## Known limitations

-   This project targets **Windows x64**. It is not a cross-platform
    launcher.
-   "Zero-install" refers to avoiding a conventional installation of the
    project's Python and Git toolchain on the host. It does not mean the
    host needs no drivers, runtime support, permissions, or compatible
    hardware.
-   Portable execution is not guaranteed on locked-down corporate or
    school computers. AppLocker, Windows Defender Application Control
    (WDAC), Device Guard, antivirus, or removable-media policies may
    block execution.
-   GPU acceleration depends on the target PC's hardware, driver
    versions, and the Ollama build. A drive containing GPU libraries
    cannot replace a compatible host GPU driver.
-   Model performance depends on RAM, VRAM, CPU, quantization, and
    context size. The same model may run at very different speeds on
    different PCs.
-   The included Streamlit application is a simple chat UI. It does not
    provide persistent vector search, repository indexing, multi-file
    upload management, authentication, or multi-user access.
-   Aider's features and model compatibility may change. Check the
    official Aider documentation when upgrading.
-   An external SSD can be removed or disconnected accidentally. Close
    Ollama, Aider, and Streamlit before unplugging the drive.

## License

This project is distributed under the MIT License. Add a `LICENSE` file
containing the full MIT License text and the appropriate copyright
holder and year before publishing.

------------------------------------------------------------------------

**Project links**

-   Ollama: <https://ollama.com/>
-   Aider: <https://aider.chat/>
-   Streamlit: <https://streamlit.io/>
-   PortableGit / Git for Windows: <https://git-scm.com/download/win>
-   WinPython: <https://winpython.github.io/>
