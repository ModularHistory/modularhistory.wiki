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
        <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10" target="_blank">Windows Subsystem for Linux</a> with <u><strong>WSL 2</strong></u> and <u><strong>Ubuntu 18.04</strong></u>. All  software installations other than Docker must be made within this Linux subsystem.*
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/install/" target="_blank">Docker Desktop for Windows</a>
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/wsl/#install" target="_blank">WSL integration</a> to allow executing Docker commands within your Linux subsystem
        <img src="https://user-images.githubusercontent.com/25336795/108016335-1f587d00-6fc7-11eb-8c34-b149700cfd04.png" style="max-width: 500px; display: block;" />
      </li>
      <li>
        <details>
        <summary>
          <strong>Recommended</strong>: <a href="https://www.microsoft.com/store/productId/9N0DX20HK701" target="_blank">Windows Terminal</a>, with the default shell set to Ubuntu-18.04.
        </summary>
        <ul>
          <li>
            To make Ubuntu-18.04 the default shell for Windows Terminal, click Settings, as shown below:
            <img src="https://user-images.githubusercontent.com/25336795/108099834-f4f3d780-7039-11eb-8fef-517aafb8b331.PNG" style="max-width: 750px; display: block;" />
            Then, in the settings.json file, replace the "defaultProfile" value with the guid of Windows.Terminal.Wsl, as shown below:
            <img src="https://user-images.githubusercontent.com/25336795/108099846-f9b88b80-7039-11eb-86df-7b72591dd987.PNG" style="max-width: 750px; display: block;" />
          </li>
          <li>
            Alternatively, to open a shell in your Linux subsystem without making WSL the default shell, just click the caret and select Ubuntu 18.04, as shown below:
  <img src="https://user-images.githubusercontent.com/25336795/107825095-60d2f900-6d37-11eb-9ac7-6e2f2bc37240.PNG" style="max-width: 750px; display: block;" />
          </li>
        </ul>
        </details>
      </li>
      <li>
        <a href="#universal-prereqs">universal prereqs</a>
      </li>
    </ul>
  * Applications that run on Linux in production (like ModularHistory.com) cannot be reliably developed on Windows, because key software (including Python) behaves differently on Windows vs. Unix-based operating systems. Windows Subsystem for Linux solves this problem.
</details>

## Universal prereqs
* **Recommended**: [Visual Studio Code](https://code.visualstudio.com/) IDE

# Setup steps
1. Open a `bash` shell.
   * On MacOS or Linux, open the Terminal app (or your terminal application of choice, e.g., iTerm).
   * On Windows, open the Ubuntu 18.04 LTS app. ([This requires WSL](#windows-prereqs).)
2. `cd` to the directory that will contain your copy of the modularhistory project. **Note**: Windows users might want to use a directory in the mounted Windows filesystem (e.g., `/mnt/c/Users/$USER`) so that the project can be easily opened in an IDE like [Visual Studio Code](https://code.visualstudio.com/) or [PyCharm](https://www.jetbrains.com/pycharm/).

3. Clone the modularhistory repo and enter the project directory.

   ```
   git clone https://github.com/ModularHistory/modularhistory.git && cd modularhistory
   ```
4. Run ModularHistory's setup script (using a bash subshell). **Warning**: This could take a while to complete. For the most part, you can leave it running without paying attention to it; however, it may prompt for your password a couple times in order to install packages that require root access.

   ```
   bash setup.sh
   ```
5. Spin everything up.

   ```
   docker-compose up -d dev
   ```
6. Watch the container logs to make sure things are healthy.

   ```
   docker-compose logs -f
   ```

## Troubleshooting
If the setup script fails (and doesn't provide instructions on how to proceed), please [report the issue](https://github.com/ModularHistory/modularhistory/issues).