# Prereqs
## MacOS prereqs
* [Docker Desktop for Mac](https://docs.docker.com/docker-for-mac/install/)
* [Universal prereqs](#universal-prereqs)

## Windows prereqs
* [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) _with WSL 2 and Ubuntu 18.04_. **Note**: _All  software installations other than Docker must be made within this Linux subsystem._ Applications that run on Linux in production (like ModularHistory.com) cannot be reliably developed on Windows, because key software (including Python) behaves differently on Windows vs. Unix-based operating systems. Windows Subsystem for Linux solves this problem by allowing developers to work with a Linux environment (without requiring a virtual machine). To install software within the Linux subsystem:
  1. Open the "Ubuntu 18.04 LTS" app. (This opens a terminal within the subsystem.)
  2. In the Ubuntu terminal, run the command to install the software.
* [Docker Desktop for Windows](https://docs.docker.com/docker-for-windows/install/)
* [Universal prereqs](#universal-prereqs)

## Universal prereqs
* A [GitHub Personal Access Token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with `repo` and `workflow` permissions

# Recommendations
* Use [Visual Studio Code](https://code.visualstudio.com/), [PyCharm](https://www.jetbrains.com/pycharm/), or a similar full-featured IDE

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
   poetry run invoke seed --remote
   ```
4. Spin everything up.
   ```
   docker-compose up -d --build dev
   ```
5. Watch the container logs to make sure things are healthy.
   ```
   docker-compose logs -f
   ```