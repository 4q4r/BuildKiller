<div align="center">

<h1>🛠️ BuildKiller</h1>

<p>Python script that copies a local file with random-byte padding and re-submits each copy to VirusTotal to read the detection statistics.</p>

[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![API](https://img.shields.io/badge/VirusTotal-vt--py-394EFF?style=for-the-badge&logo=virustotal&logoColor=white)](https://github.com/VirusTotal/vt-py)
[![Interface](https://img.shields.io/badge/Interface-CLI-333333?style=for-the-badge&logo=gnubash&logoColor=white)](#-usage)
[![Scope](https://img.shields.io/badge/Scope-authorized--use-2E7D32?style=for-the-badge)](#-destructive-scope)
[![Tests](https://img.shields.io/badge/Tests-none-B00020?style=for-the-badge)](#️-known-defects-and-limits)

<p><a href="#-what-it-does">What it does</a> · <a href="#-how-a-run-works">How a run works</a> · <a href="#-destructive-scope">Destructive scope</a> · <a href="#-network-and-data-handling">Data handling</a> · <a href="#-usage">Usage</a> · <a href="#️-known-defects-and-limits">Defects</a></p>

</div>

> **Authorized use only.** This is a lab utility for defensive malware triage. Run it only on files you own or are explicitly authorised to analyse, on an isolated host, and never on production builds, customer data, credentials, or proprietary source. Submitting a file to VirusTotal discloses it to VirusTotal and its partners, and that disclosure cannot be undone. Nothing here is a substitute for a real incident-response process.

## 📑 Table of Contents

- [What It Does](#-what-it-does)
- [How a Run Works](#-how-a-run-works)
- [Destructive Scope](#-destructive-scope)
- [Network and Data Handling](#-network-and-data-handling)
- [Requirements and Setup](#️-requirements-and-setup)
- [Usage](#-usage)
- [Project Layout](#️-project-layout)
- [Known Defects and Limits](#️-known-defects-and-limits)
- [Contributing](#-contributing)
- [License](#-license)

## 🎯 What It Does

`main.py` takes one operator-supplied path, hashes it with SHA-256, then loops forever. Each iteration copies the file into the current working directory as `new_file_<unix-timestamp>.exe`, appends random bytes until the copy reaches a random target between 1 and 8 MiB, hashes the copy, uploads it to VirusTotal, waits for the analysis to finish, and reads four counters from `last_analysis_stats`: malicious, type-unsupported, undetected, and harmless. It then formats a Telegram message with those counters, sends it, and deletes the copy.

The repository description calls this "killing the build, and possibly the source, of malware". That is a metaphor: the script does not detect, patch, clean, or remove malware, and it does not touch build artefacts. Its only effect on the sample is that padded copies of it reach VirusTotal, where additional vendors may produce detections. Whether detections actually increase is decided by those vendors, not by this code, and the script does not check for that outcome.

What is implemented, precisely:

- one input path, hard-coded as a non-ASCII placeholder and edited by hand;
- SHA-256 via a 256-byte streaming buffer for the original and for every copy;
- padding with `random.randint` bytes, not cryptographic randomness;
- one VirusTotal upload per iteration with `wait_for_completion=True`;
- one Telegram `sendMessage` attempt per iteration;
- deletion of the generated copy after the upload;
- no exit condition, no throttle, no local analysis.

## 🔬 How a Run Works

```mermaid
flowchart TD
    A[Edit file_path, API_KEY, API_TOKEN] --> B[SHA-256 of the original]
    B --> C[Next iteration]
    C --> D[Copy to new_file_TIMESTAMP.exe in CWD]
    D --> E[Append random bytes to 1-8 MiB target]
    E --> F[SHA-256 of the padded copy]
    F --> G[Upload to VirusTotal, wait for completion]
    G --> H[Read last_analysis_stats]
    H --> I[Build Telegram message]
    I --> J[requests.get sendMessage]
    J --> K[Delete the padded copy]
    K --> C
    G -->|APIError| L[Print error and continue]
    L --> C
```

The intended order is copy, pad, hash, upload, notify, delete. Two deviations from that order are real: an `APIError` from VirusTotal skips the delete for that iteration, and the undefined `chat_id` in the notification raises `NameError`, which is not caught, so the process aborts after the first successful upload and leaves the copy on disk.

## 💥 Destructive Scope

The tool is destructive in exactly one narrow sense: it writes and deletes files in the directory you launch it from, and it publishes the uploaded sample to a third party.

| Action | What it affects |
| :-- | :-- |
| Deletes | Only `new_file_<unix-timestamp>.exe` copies created by the script itself, and only after a successful upload path reaches `delete_file`. |
| Writes | One padded copy per iteration in the current working directory, up to 8 MiB plus the original size. The count is unbounded while the process runs. |
| Leaves behind | A copy on `Ctrl-C` between write and delete, on a `NameError` or any other uncaught exception, and on `APIError` before deletion. |
| Does not touch | The input file, build outputs, project directories, the registry, running processes, or anything outside the launch directory. It does not terminate processes. |
| Does not do | Name-pattern matching, recursive traversal, binary patching, local malware detection, or cleaning. The target is a single path literal. |

Two operational traps follow from the write path. The copy name has one-second resolution, so a second process started in the same second against the same directory can overwrite the first copy. And because the script never exits by itself, an unattended run keeps adding and removing copies until you stop it or the API quota stops it.

## 📡 Network and Data Handling

Every iteration sends the full file, with the random padding appended, to VirusTotal through `vt-py`. VirusTotal distributes submitted samples to security vendors and keeps them; treat every upload as irreversible public disclosure of that file's contents. Never point this script at documents, keys, tokens, customer records, internal source trees, or production binaries.

The script also attempts one Telegram `sendMessage` per iteration. The message contains the four detection counters and no file content. The bot token is hard-coded in `main.py`, and the call references `chat_id`, which the file never defines; see the defect list. A filled-in token committed to this repository is a leaked credential.

Both credentials are module-level string literals with empty values. There is no environment-variable or config-file support, so the only way to run the script as written is to edit and save secrets into the source file.

## ⚙️ Requirements and Setup

- Python 3 with `vt-py` and `requests`, as listed in `requirements.txt`. No version is pinned.
- A VirusTotal API key with upload quota; uploads count against that account's limits.
- Optional: a Telegram bot token and a chat ID, if you repair the notification path.
- No virtual environment is provided; create your own.

```sh
git clone https://github.com/4q4r/BuildKiller.git
cd BuildKiller
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

## 🕹️ Usage

Edit `main.py` before the first run:

1. Replace the `file_path` placeholder with the absolute path of the sample. The placeholder is not a real path, and the script exits with "file not found" until it is replaced.
2. Put your VirusTotal API key into `API_KEY`.
3. Put your Telegram bot token into `API_TOKEN`, and define the missing `chat_id` or delete the notification block.
4. Run the script and stop it with `Ctrl-C` when you have enough submissions.

```sh
python3 main.py
```

There is no `if __name__ == "__main__"` guard, so importing the module starts the loop and the network traffic. The output is a stream of console lines: the original hash, one "pumping" line, the new hash, an upload line, then a separator per iteration.

## 🗂️ Project Layout

```text
BuildKiller/
├── main.py           # the entire tool: hashing, padding, VirusTotal upload, Telegram notify
├── requirements.txt  # vt-py and requests, unpinned
├── LICENSE           # GNU GPL v3 text
├── README.md         # this document
└── .gitignore        # standard Python ignores, including .env and virtualenvs
```

The directory holds no package metadata, no tests, no CI configuration, and no configuration file; every knob is a literal inside `main.py`.

## ⚠️ Known Defects and Limits

| Defect | Effect |
| :-- | :-- |
| `chat_id` is never defined | The first successful upload raises `NameError` in the notification block; the exception is not caught by the `APIError` handler, so the loop aborts and the padded copy is left behind. |
| `user_id = 111111` is defined but unused | Editing it does nothing; the code never reads it. |
| `new_hash` is a module global | `_extracted_from_upload_file_4` reads `new_hash` from the enclosing module, so `upload_file()` only works when called from the main loop after the global is set. |
| `client.close()` runs only on success | An `APIError` path returns without closing the VirusTotal client. |
| No rate limiting | Each iteration uploads; quota failures are printed and the loop instantly retries. |
| No `__main__` guard | Importing the module executes the infinite loop. |
| Whole-file read | `f.read()` loads the entire input into memory before padding, regardless of its size. |
| Fixed `.exe` extension | Copies of non-PE files are named `.exe`, which mislabels them for anyone reading the directory. |
| Random target can be below the input size | When the original is already larger than the chosen 1-8 MiB target, no padding is added, the copy hash equals the original hash, and VirusTotal receives a duplicate. |
| Padding uses `random` | Not `secrets`; the padding is not cryptographically random, which matters only if you treat the bytes as a nonce. |
| Credentials live in source | No environment or config support; committing a real key or token leaks it. |
| No tests, no CI, unpinned dependencies | Nothing verifies behaviour or reproduces the environment. |

## 🤝 Contributing

Pull requests are welcome. Keep the code PEP 8 compliant, describe the behavioural change in the pull request, and never commit API keys, bot tokens, or real malware samples. The most useful first fixes are the undefined `chat_id`, the missing `__main__` guard, and a delete path that runs even when the upload or notification fails.

## 🧾 License

GNU General Public License v3.0. See [`LICENSE`](LICENSE) for the full text. The script uploads files to a third-party service and comes with no warranty; you are responsible for having the right to submit every sample you point it at.
