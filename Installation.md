Every route ends with a `n0itall` command you can run from any terminal. The command has no `@` in it because `@` is not usable in a command name on every system.

**Requirements:** Python 3.8 or newer. Nothing else.

The recommended installer is [pipx](https://pipx.pypa.io): it puts the app in its own environment and the command on your PATH.

| System | Status |
|---|---|
| Linux (Omarchy / Arch) | Developed and tested here |
| Windows | Install steps confirmed; the tools have had little testing |
| macOS | Runs; MAC addresses are currently blank (see [[Troubleshooting]]) |

## Linux (Omarchy / Arch)

```
sudo pacman -S --needed python-pipx
pipx ensurepath
```

Close and reopen the terminal, then:

```
pipx install git+https://github.com/hamien/n0itall
n0itall
```

- **Other distributions:** install pipx with your package manager (`sudo apt install pipx`, `sudo dnf install pipx`). The rest is the same.
- **Better traceroute (optional):** `sudo pacman -S --needed traceroute`. Without it the Traceroute tool uses `tracepath`, which often stops short of internet destinations.
- **uv instead of pipx:** `uv tool install git+https://github.com/hamien/n0itall`.

## Windows

These steps work in Command Prompt and PowerShell. No administrator rights are needed.

1. Install Python if `py --version` does not already print 3.8 or newer:

   ```
   winget install Python.Python.3.13
   ```

2. Install pipx:

   ```
   py -m pip install --user pipx
   py -m pipx ensurepath
   ```

3. Install n0it@ll (this form needs no Git):

   ```
   py -m pipx install https://github.com/hamien/n0itall/archive/refs/heads/main.zip
   ```

4. **Close the window and open a new one.** The PATH change from step 2 only reaches windows opened after it. Until then `pipx` and `n0itall` are "not recognized".

5. Run it:

   ```
   n0itall
   ```

- Use **Windows Terminal** for correct colours and line characters.
- If Windows Defender Firewall asks about Python, allow it on **private networks**, or scans and discovery may find nothing.

## macOS

1. Install [Homebrew](https://brew.sh) if `brew --version` fails.
2. Install pipx:

   ```
   brew install pipx
   pipx ensurepath
   ```

   Close and reopen Terminal.

3. Install and run:

   ```
   pipx install https://github.com/hamien/n0itall/archive/refs/heads/main.zip
   n0itall
   ```

- **Local Network permission:** the first scan may ask whether your terminal may find devices on the local network. Allow it. It can be changed later under System Settings > Privacy & Security > Local Network.
- **Without Homebrew:** `xcode-select --install`, then `python3 -m pip install --user pipx` and `python3 -m pipx ensurepath`.

## Other ways

**From a wheel file** (for a machine with no GitHub access). Build on any machine, copy the `.whl` from `dist/`:

```
uv build                      # or: python -m build
pipx install n0itall-<version>-py3-none-any.whl
```

**Without installing:**

```
git clone https://github.com/hamien/n0itall
cd n0itall
python3 -m n0itall            # Windows: py -m n0itall
```

On Linux and macOS a checkout can also be run as `./n0it@ll`.

**Plain pip, no pipx:** `python3 -m pip install --user https://github.com/hamien/n0itall/archive/refs/heads/main.zip`, then `python3 -m n0itall`.

## Uninstall

```
pipx uninstall n0itall
```

Saved scans stay behind in the data folder listed in [[Using n0it@ll]]; delete that folder to remove them.
