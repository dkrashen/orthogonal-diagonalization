# Orthogonal diagonalization (demo)

Small **Jupyter** notebook that shows how eigenvalues and eigenvectors of a **symmetric** matrix can be found numerically, using ideas you meet when discussing **orthogonal diagonalization**.

## Ideas in a few sentences

For a symmetric matrix \(A\), you can (in theory) pick an **orthonormal** basis of eigenvectors. That is the geometric picture behind writing \(A = QDQ^{\mathsf T}\) with \(Q\) orthogonal and \(D\) diagonal.

This demo does not prove the theorem. It lets you **watch** one standard numerical approach:

1. **Power iteration** — keep applying \(A\) to a vector and renormalizing; the direction usually lines up with the eigenvector for the **largest** eigenvalue (in absolute value). A **Rayleigh quotient** estimates the matching eigenvalue.
2. **Gram–Schmidt** — after you know one eigenvector, you work in the subspace **perpendicular** to it and repeat, which matches the fact that for symmetric \(A\), different eigenspaces are orthogonal.

## Files

- `eigen_power_iteration.ipynb` — random symmetric \(3 \times 3\) example, power iteration, then finding the other eigenpairs.
- `requirements.txt` — same dependency list as `pyproject.toml`, for a one-line `pip install`.

## Installation and running

This project is set up for **Python 3.13 or newer** (see `pyproject.toml`). If `python --version` shows something older, install a current Python from [python.org](https://www.python.org/downloads/) (Windows and macOS) or use your system package manager (Linux), then try again.

The commands below assume you have opened a terminal **in this folder** (the one that contains `eigen_power_iteration.ipynb`).

### Option A: `uv` (simplest if you already use it)

If you use [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run jupyter notebook eigen_power_iteration.ipynb
```

### Option B: `python -m venv` and `python -m pip` (no uv)

These steps work on **macOS, Linux, and Windows** (PowerShell or Command Prompt).

1. **Create a virtual environment** in this folder:

   ```bash
   python3 -m venv .venv
   ```

   On Windows, if `python3` is not found, try:

   ```bash
   py -3.13 -m venv .venv
   ```

   or:

   ```bash
   python -m venv .venv
   ```

2. **Activate** the environment:

   - **macOS / Linux (bash or zsh):**  
     `source .venv/bin/activate`
   - **Windows PowerShell:**  
     `.\.venv\Scripts\Activate.ps1`  
     If execution policy blocks this, run once in PowerShell (your user account is enough):  
     `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
   - **Windows Command Prompt (cmd.exe):**  
     `.\.venv\Scripts\activate.bat`

3. **Upgrade pip** (recommended once per new venv):

   ```bash
   python -m pip install --upgrade pip
   ```

4. **Install packages** needed for the notebook (from this folder):

   ```bash
   python -m pip install -r requirements.txt
   ```

   That file lists the same packages as `pyproject.toml`. If you prefer not to use a file, you can instead run:  
   `python -m pip install "numpy>=2.4.4" "jupyter>=1.1.1" "ipykernel>=7.2.0"`.

5. **Start Jupyter** and open the demo:

   ```bash
   python -m jupyter notebook eigen_power_iteration.ipynb
   ```

   A browser tab should open. When you are done, stop the server with **Ctrl+C** in the terminal, then type `deactivate` to leave the virtual environment.

### Using Visual Studio Code

1. Install the **Python** extension (Microsoft) from the Extensions view. If VS Code suggests the **Jupyter** extension for notebooks, install that too (it improves the notebook UI and kernel picker).
2. **File → Open Folder…** and choose this demo folder.
3. Open `eigen_power_iteration.ipynb`.
4. At the top of the notebook, **Select Kernel** (or “Pick another kernel…”):
   - Choose **Python Environments…**, then the interpreter inside `.venv` (for example `.venv/bin/python` on macOS/Linux or `.venv\Scripts\python.exe` on Windows).
5. Run cells with the **Run** buttons or **Shift+Enter**.

If `.venv` does not appear yet, create it using Option A or B above, then use **Command Palette → Python: Select Interpreter** and pick `.venv`.

You can also use **Command Palette → Python: Create Environment…**, choose **Venv**, and select `requirements.txt` when asked for dependencies; then open the notebook and pick that new environment as the kernel.

### Windows tips

- Prefer **64-bit** Python from the python.org installer. On the installer screen, enabling **“Add python.exe to PATH”** avoids common “command not found” issues.
- Use **PowerShell** or **cmd** from the **Start** menu; `cd` to the folder where you cloned or copied this demo before running the commands in Option B.
- If antivirus software blocks script activation, Option A (`uv`) or running Jupyter after activation usually still works once `.venv` is trusted.

### Check that it worked

With the venv activated:

```bash
python -c "import numpy, jupyter; print('OK')"
```

You should see `OK` printed. If not, copy the full error message when asking for help.
