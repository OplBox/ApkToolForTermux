# Apktool Termux Project

This project contains a configuration for `apktool` to work correctly on Termux, including a workaround for `aapt2` using QEMU and a command wrapper with zsh completion.

## Files

*   `apktool_2.10.0.jar`: The `apktool` executable.
*   `bin/apktool`: A wrapper script that automatically uses the correct `aapt2` when building.
*   `prebuilt/linux/aapt2_64`: The QEMU wrapper for `aapt2`.
*   `prebuilt/linux/aapt2_64.elf`: The x86_64 `aapt2` binary.
*   `completion/zsh/_apktool`: The zsh completion script.

## Installation

1.  **Move files to your home directory:**
    ```bash
    cp -r apktool_2.10.0.jar bin prebuilt completion ~/.
    ```
2.  **Ensure `~/bin` is in your PATH:**
    Add the following line to your `~/.zshrc` or `~/.bashrc`:
    ```bash
    export PATH=$HOME/bin:$PATH
    ```
3.  **Install zsh completion:**
    Move the completion script to your oh-my-zsh completions directory:
    ```bash
    mv ~/completion/zsh/_apktool ~/.oh-my-zsh/completions/
    ```
4.  **Source your shell profile:**
    ```bash
    source ~/.zshrc
    # or
    source ~/.bashrc
    ```

## Pushing to GitHub

1.  **Create a new repository on GitHub:**
    Go to [https://github.com/new](https://github.com/new) and create a new repository. Let's call it `apktool-termux-config`.

2.  **Initialize git in this project directory:**
    ```bash
    git init
    git add .
    git commit -m "Initial commit: Apktool setup for Termux"
    ```

3.  **Add the remote and push:**
    Replace `OplBox` with your GitHub username if it's different.
    ```bash
    git remote add origin git@github.com:OplBox/apktool-termux-config.git
    git branch -M main
    git push -u origin main
    ```
