# Prereqs

* **Windows users only**: [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10), with WSL 2 and Ubuntu 18.04
* [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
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