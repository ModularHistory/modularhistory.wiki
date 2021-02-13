# Prereqs
## MacOS prereqs
* [Docker Desktop for Mac](https://docs.docker.com/docker-for-mac/install/)
* [Universal prereqs](#universal-prereqs)

## Windows prereqs
<details>
  <summary>Click to expand</summary>
    <ul>
      <li>
        <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10" target="_blank">Windows Subsystem for Linux</a> <i>with WSL 2 and Ubuntu 18.04</i>. <em>Note</em>: <i>All  software installations other than Docker must be made within this Linux subsystem.</i> Applications that run on Linux in production (like ModularHistory.com) cannot be reliably developed on Windows, because key software (including Python) behaves differently on Windows vs. Unix-based operating systems. Windows Subsystem for Linux solves this problem. To install software within the Linux subsystem, use <a href="https://www.microsoft.com/store/productId/9N0DX20HK701" target="_blank">Windows Terminal</a> to open a shell in your Linux subsystem, then run the command that installs the software (for Ubuntu or bashonwindows).
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/install/" target="_blank">Docker Desktop for Windows</a>, with <a href="https://docs.docker.com/docker-for-windows/wsl/#install" target="_blank">WSL integration</a>
      </li>
      <li>
        <a href="https://www.microsoft.com/store/productId/9N0DX20HK701" target="_blank">Windows Terminal</a>. <em>Note</em>: To use Windows Terminal to open a shell in your Linux subsystem, click the caret and select Ubuntu 18.04, as shown below:
  <img src="https://user-images.githubusercontent.com/25336795/107825095-60d2f900-6d37-11eb-9ac7-6e2f2bc37240.PNG" />
      </li>
      <li>
        <a href="#universal-prereqs">Universal prereqs</a>
      </li>
</details>

## Universal prereqs
* [Python 3.7+](https://docs.python-guide.org/starting/installation/)
* [pyenv](https://github.com/pyenv/pyenv-installer)
* [poetry](https://python-poetry.org/docs/#osx-linux-bashonwindows-install-instructions)
* A [GitHub Personal Access Token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with `repo` and `workflow` permissions
* **Recommended**: [Visual Studio Code](https://code.visualstudio.com/) IDE

# Setup steps
1. Clone the modularhistory repository.
   ```
   git clone https://github.com/ModularHistory/modularhistory.git
   ```
2. Run ModularHistory's setup script. 
   
   **Windows users must use the Bash shell available through [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)**.
   ```
   cd modularhistory && ./setup.sh
   ```
   If the script fails (without providing instructions on how to proceed), please [report the issue](https://github.com/ModularHistory/modularhistory/issues).
3. Seed your dev environment with media files, a .env file, and a db init script.
   ```
   docker-compose run django poetry run invoke seed --remote
   ```
4. Spin everything up.
   ```
   docker-compose up -d --build dev
   ```
5. Watch the container logs to make sure things are healthy.
   ```
   docker-compose logs -f
   ```