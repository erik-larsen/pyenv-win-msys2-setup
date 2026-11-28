# pyenv-win-msys2-setup

Get [pyenv-win](https://github.com/pyenv-win/pyenv-win) working in MSYS2 shells (CLANG64, MINGW64, etc.).

1. Install pyenv-win from MSYS2 shell:
    ```
    git clone https://github.com/pyenv-win/pyenv-win.git $USERPROFILE/.pyenv
    ```

2. Setup pyenv-win from MSYS2 shell:
    ```
    notepad ~/.bashrc
    ```
    Then add env vars and paths:
    ```
    export PYENV_ROOT="$USERPROFILE/.pyenv/pyenv-win"
    export PATH="$PYENV_ROOT/shims:$PYENV_ROOT/bin:$PATH"
    export PYENV="$(cygpath -w "$PYENV_ROOT")\\"
    export PYENV_HOME="$PYENV"
    ```

3. Confirm pyenv-win works.  **Re-open** MSYS2 shell:
    ```
    pyenv install 3.12
    ```
    To install (choose your version), and then confirm:
    ```
    pyenv global 3.12
    pyenv local 3.12
    python -V
    pip -V
    ```
