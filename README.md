# Subset simulation MatFlow paper

Analysis instructions and Jupyter notebook for the subset simulation MatFlow paper entitled "An application-agnostic framework for rare-event estimation using delayed-acceptance subset simulation"

## Notebook setup

Use a Python 3.13.12 virtual environment and the lock for your platform:

| Platform | Lock file |
| --- | --- |
| Windows x64 | [requirements-lock-windows-x64.txt](./requirements-lock-windows-x64.txt) |
| Linux x64 (glibc) | [requirements-lock-linux-x64.txt](./requirements-lock-linux-x64.txt) |
| macOS Apple Silicon | [requirements-lock-macos-arm64.txt](./requirements-lock-macos-arm64.txt) |

For example, on Windows with `uv`, create a local `.venv` and install the lock:

```powershell
uv venv --python 3.13.12 --seed .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock-windows-x64.txt
```

Select that environment as the kernel for [analysis.ipynb](./analysis.ipynb).
For cells that load saved workflow results, set `root_path` to the directory
containing those results.

These locks are fresh resolutions, not exports of the original notebook kernel.
The Windows lock passed installation and notebook import smoke tests. The Linux
and macOS locks passed cross-platform dependency resolution and installation
dry runs only; notebook execution still needs validation on those platforms.
On platforms not listed above, install from
[requirements.txt](./requirements.txt) instead; the resolved versions may differ.

To refresh the locks, run these from the repository root with `uv`. The constraint
allows the specific HPCFlow prerelease required by the pinned MatFlow version.

```shell
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform x86_64-pc-windows-msvc --constraint - --no-strip-extras --upgrade --output-file requirements-lock-windows-x64.txt requirements.txt
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform x86_64-unknown-linux-gnu --constraint - --no-strip-extras --upgrade --output-file requirements-lock-linux-x64.txt requirements.txt
echo 'hpcflow==0.5.0a2' | uv --no-config pip compile --python-version 3.13.12 --python-platform aarch64-apple-darwin --constraint - --no-strip-extras --upgrade --output-file requirements-lock-macos-arm64.txt requirements.txt
```
