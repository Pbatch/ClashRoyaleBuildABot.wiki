### Wiki: Bot Installation Setup Guide
---
### Prerequisites
- Ensure PowerShell (Windows) or Bash (Linux) is ready to use.
- Have administrative access if needed.

#### Step 1: Open a Shell
- **Windows:** Open PowerShell.
- **Linux:** Open Bash.

#### Step 2: Clone the Repository
- Clone the repository using the command:
  ```bash
  git clone https://github.com/Pbatch/ClashRoyaleBuildABot.git
  ```

> [!NOTE]  
> Don't install the bot (or anything for that matter) in the system32 folder, the bot won't work properly


#### Step 3: Enter Repository Directory
- Navigate to the bot directory:
  ```bash
  cd ClashRoyaleBuildABot
  ```

#### Step 4: Create a Virtual Environment
- Set up a Python virtual environment to manage dependencies:
  ```bash
  uv venv --python 3.12
  ```

#### Step 5: Activate the Virtual Environment
- Activate the environment to isolate your project:
  - **Windows (Powershell):**
    ```powershell
    .venv\Scripts\Activate.ps1
    ```
  - **Windows (Command Prompt):**
    ```cmd
    .venv\Scripts\Activate.bat
    ```
  - **macOS / Linux:**
    ```cmd
    .venv/bin/activate
    ```

#### Step 6: Install Dependencies
- Install the necessary project dependencies:
  ```bash
  uv sync --extra cpu
  ```
- If you are confident that your GPU will work with ONNX, instead run:
  ```bash
  uv sync --extra gpu
  ```
- For development purposes, install the dev dependencies and the pre-commit hooks:
  ```bash
  uv sync --extra cpu --extra dev
  pre-commit install
  ```

### Testing the Bot
Now, let’s verify that the bot operates correctly:

- Ensure you're in the Clash Royale lobby.
- Start the bot using:
  ```bash
  uv run python main.py
  ```

### Important Note
- Always ensure your virtual environment `.venv` is activated each time you start the bot.