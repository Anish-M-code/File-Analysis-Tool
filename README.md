# File-Analysis Tool

<p align="center">
<img src="https://img.shields.io/badge/License-GPL%20v3.0-green" alt="License: GPL v3.0">
<img src="https://img.shields.io/badge/Platform-linux-inactive" alt="Platform: Linux">
</p>

File-Analysis Tool (FAT) is an interactive command-line tool for Linux, written in
Python and developed for Kali Linux. It puts the first checks you would run on an
unknown file into one menu, so you do not have to run each tool by hand.

Under the menu it uses tools that already exist: ExifTool and MAT2 for metadata,
VirusTotal (through PyDefender) for malware checks, and John the Ripper for
password recovery on protected files.

## Why you might use it

- You received a file you do not recognize, such as an email attachment or a
  downloaded document, and you want to look at it before you open it.
- You want to know what a file really is, not just what its name claims.
  FAT prints the detected file type first, then the metadata behind it, such
  as author, dates, or a GPS location stored in a photo.
- You want a second opinion on a suspicious file or URL. FAT can send a file
  or URL to VirusTotal and show how many antivirus engines flagged it.
- You locked yourself out of an archive or document that is yours and want to
  try to recover the password with a wordlist, or with a plain John the Ripper
  run if you have no wordlist.

## Features

The main menu (`FAT/menu.py`) offers:

1. **Analyze File** - detect the file type, then inspect metadata with
   ExifTool or MAT2. If ExifTool finds GPS coordinates, FAT prints a Google
   Maps link for the location.
2. **Check For Suspicious Document** - scan a file or a URL with VirusTotal
   through the bundled PyDefender module.
3. **Crack Password Protected Files** - recover passwords for ZIP, RAR, GPG,
   DMG, KeePass (`.kdbx`), and Microsoft Office (`.docx`, `.pptx`, `.xlsx`)
   files, with your own wordlist or without one.
4. **About this software** - credits for the contributors.

## Requirements

- Linux (developed for Kali Linux). The first-run installer uses
  `apt-get`, so a Debian-based system is the practical target.
- Python 3 and `pip3`.
- The Python packages in `requirements.txt`: `prompt-toolkit` and
  `virustotal-python`.
- System tools: on the first run, FAT checks for `mat2`, `exiftool`, and
  `python3-pip`, and installs them with `apt-get` if they are missing. The
  first run asks for `sudo` for this.
- John the Ripper and its `*2john` helpers (for example `zip2john`) for the
  password-cracking menu. The first-run installer does not install John, so
  install it from your distribution packages if it is missing.
- An internet connection and a VirusTotal API key for the suspicious-file
  check. You can get a free key from
  [VirusTotal](https://www.virustotal.com/gui/join-us). FAT asks for the key
  the first time you use that menu and stores it in a local `api_key` file.

## Install

```bash
git clone https://github.com/Anish-M-code/File-Analysis-Tool.git
cd File-Analysis-Tool
pip3 install -r requirements.txt
python3 setup.py
```

`setup.py` appends a `FAT` alias to your `~/.bashrc`. Close and reopen the
terminal after running it, so the alias takes effect.

## Usage

Run the tool from the root of the cloned repository (the first run needs to
find the bundled `FAT` directory):

```bash
python3 FAT
```

Or, after `setup.py`, just type `FAT` in a new terminal.

![Main menu of File Analysis Tool in a terminal](DEMO/signal-2020-06-25-220856.png)

The screenshots in this README were taken with an earlier build, where the
menu had a separate "Detect Filetype" entry. In the current build, file type
detection is the first step of **Analyze File**, and the menu numbers are as
listed under [Features](#features).

### Analyze a file (metadata and file type)

1. Choose `1) Analyze File` in the main menu.
2. Choose `1` for ExifTool or `2` for MAT2.
3. Enter the file or folder name when prompted.

FAT prints the detected file type, then the metadata. With ExifTool it also
checks for GPS coordinates and prints a Google Maps link when a location is
found. The tool does not remove metadata; MAT2 is used here to inspect it.

![ExifTool metadata output for a ZIP file, ending with "No Location Details Was Found"](DEMO/signal-2020-06-25-222429.png)

File type detection on its own, for example for a GPG-encrypted KeePass file:

![Detected file type output: "PGP symmetric key encrypted data"](DEMO/signal-2020-06-25-222329~2.png)

### Check a suspicious file or URL

1. Choose `2) Check For Suspicious Document` in the main menu.
2. Enter your VirusTotal API key if this is the first use.
3. Choose `1) File Scan` or `2) Url Scan`, then enter the file path or URL.

![PyDefender menu with File Scan and Url Scan options](DEMO/signal-2020-06-25-221317.png)

Do not upload personal or sensitive files: scanning a file sends it to
VirusTotal. PyDefender warns about this before you enter a file path.
Free VirusTotal keys are rate limited; the module reports
"Maximum four scans per minute" when that limit is hit.

### Crack a password-protected file

1. Choose `3) Crack Password Protected Files` in the main menu.
2. Choose `1) Crack Password using Wordlist` or
   `2) Crack password without Wordlist`.
3. Enter the password-protected file, and the wordlist path if you chose
   option 1.

Supported files are ZIP, RAR, GPG, DMG, KeePass (`.kdbx`), and Microsoft
Office documents (`.docx`, `.pptx`, `.xlsx`). FAT converts the file with the
matching `*2john` helper and hands the result to John the Ripper.

![Password cracking menu prompting for a ZIP file and a wordlist choice](DEMO/signal-2020-06-25-222424.png)

Only crack passwords on files you own or have permission to open. Cracking can
also take a long time, and it may fail if the password is not in your wordlist
(option 1) or is not found by the plain John run (option 2).

### About

Choose `4) About this software` in the main menu to see the contributors
listed in the program itself.

## Notes

- This is an interactive terminal tool. There are no command-line flags;
  every action is chosen from a menu.
- Your VirusTotal API key is written to a plain-text `api_key` file. Do not
  commit or share that file.
- This software uses office2john module to deal with Microsoft office documents, which has a different
  [License](https://github.com/magnumripper/JohnTheRipper/blob/bleeding-jumbo/run/office2john.py).

## License

File-Analysis Tool is released under the GNU General Public License v3.0.
See [LICENSE](LICENSE).

## Contributors

- [Anish](https://github.com/anish-m-code)
- [Gowtham](https://github.com/gowtham758550)
- [Raagul](https://github.com/raagul26)
- [Godwin](https://github.com/godwinujeen)
- [Godwin Joy](https://github.com/god-dark)
