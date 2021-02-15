# Prereqs
## MacOS prereqs
<details>
  <summary>Click to expand</summary>
    <ul>
      <li>
        <a href="https://docs.docker.com/docker-for-mac/install/">Docker Desktop for Mac</a>
      </li>
      <li>
        <a href="#universal-prereqs">universal prereqs</a>
      </li>
    </ul>
</details>

## Windows prereqs
<details>
  <summary>Click to expand</summary>
    <ul>
      <li>
        <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10" target="_blank">Windows Subsystem for Linux</a> <i>with WSL 2 and Ubuntu 18.04</i>. <strong>Note</strong>: <i>All  software installations other than Docker must be made within this Linux subsystem.</i> Applications that run on Linux in production (like ModularHistory.com) cannot be reliably developed on Windows, because key software (including Python) behaves differently on Windows vs. Unix-based operating systems. Windows Subsystem for Linux solves this problem.
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/install/" target="_blank">Docker Desktop for Windows</a>, with <a href="https://docs.docker.com/docker-for-windows/wsl/#install" target="_blank">WSL integration</a>
      </li>
      <li>
        <strong>Recommended</strong>: <a href="https://www.microsoft.com/store/productId/9N0DX20HK701" target="_blank">Windows Terminal</a>. <strong>Note</strong>: To use Windows Terminal to open a shell in your Linux subsystem, click the caret and select Ubuntu 18.04, as shown below:
  <img src="https://user-images.githubusercontent.com/25336795/107825095-60d2f900-6d37-11eb-9ac7-6e2f2bc37240.PNG" />
      </li>
      <li>
        <a href="#universal-prereqs">universal prereqs</a>
      </li>
</details>

## Universal prereqs
* [Python 3.7+](https://docs.python-guide.org/starting/installation/)
* A [GitHub Personal Access Token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with `repo` and `workflow` permissions
* **Recommended**: [Visual Studio Code](https://code.visualstudio.com/) IDE

# Setup steps
1. Open `bash`.
   * On Windows, open the Ubuntu 18.04 LTS app.
   * On MacOS or Linux, open the Terminal app (or your terminal application of choice, e.g., iTerm).
2. `cd` to the directory that will contain your copy of the modularhistory project. **Note**: Windows users might want to use a directory in the mounted Windows filesystem (e.g., `/mnt/c/Users/$USER`) so that the project can be easily opened in an IDE like [Visual Studio Code](https://code.visualstudio.com/) or [PyCharm](https://www.jetbrains.com/pycharm/).

3. Clone the modularhistory repo and enter the project directory.

   ```
   git clone https://github.com/ModularHistory/modularhistory.git && cd modularhistory
   ```
4. Run ModularHistory's setup script (using a bash subshell). **Warning**: This could take a while to complete. For the most part, you can leave it running without paying attention to it; however, it may prompt for your password a couple times in order to install packages that require root access.

   ```
   bash setup.sh
   ```
5. Seed your dev environment with media files, a .env file, and a db init script.

   ```
   poetry run invoke seed --remote
   ```
6. Spin everything up.

   ```
   docker-compose up -d dev
   ```
7. Watch the container logs to make sure things are healthy.

   ```
   docker-compose logs -f
   ```

## Troubleshooting
If the setup script fails (and doesn't provide instructions on how to proceed), please [report the issue](https://github.com/ModularHistory/modularhistory/issues).