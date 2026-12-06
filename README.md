# Lean4Proof releases

Installers for [Lean4Proof](https://lean4proof.vercel.app), an AI agent for theorem proving in Lean 4. The app is in beta. The full install guide is at [lean4proof.vercel.app/beta](https://lean4proof.vercel.app/beta).

## Download

Download the file for your system from the [latest release](https://github.com/hohieuai/lean4proof-releases/releases). Download Lean4Proof only from this repository or the install guide.

| System | File |
| --- | --- |
| macOS 14 or later, Apple silicon | `Lean4Proof_<version>_aarch64.dmg` |
| macOS 14 or later, Intel | `Lean4Proof_<version>_x64.dmg` |
| Windows 10 or 11, 64-bit | `Lean4Proof_<version>_x64-setup.exe` |
| Debian, Ubuntu 22.04 or later | `Lean4Proof_<version>_amd64.deb` |

## Install

The builds aren't signed yet, so macOS and Windows ask you to allow the app the first time you open it.

**macOS**

1. Open the `.dmg` file and drag **Lean4Proof** to the **Applications** folder.
2. Open Lean4Proof from Applications. macOS doesn't open it the first time. Close the message.
3. Open **System Settings > Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to the message about Lean4Proof.
4. Confirm with your password or Touch ID. Lean4Proof opens, and opens normally from then on.

**Windows**

1. Open the `.exe` file. When **Windows protected your PC** appears, click **More info**, then **Run anyway**.
2. Follow the installer. It installs Lean4Proof for your user account, with no administrator rights.
3. Open **Lean4Proof** from the Start menu.

**Linux**

```sh
cd ~/Downloads
sudo apt install ./Lean4Proof_<version>_amd64.deb
```

Open **Lean4Proof** from your applications menu, or run `lean4proof-desktop`.

## Set up

1. In **Settings > Setup**, click **Set Up Everything** to install Lean and Mathlib, about 14 GB.
2. In **Settings > API Keys**, add your own API key from Anthropic, OpenAI, Gemini API, NVIDIA NIM, W&B Inference, or Cerebras.

Lean4Proof includes no model access. Each run calls the provider you choose with your key, and that provider bills the run to your account.

To update, install the new version over the old one. Your runs, keys, Lean, and Mathlib stay as they are.

## Verify a download

Each release lists the SHA-256 checksum of every file, and a `.sha256` file sits beside each package. Before you open a file, compare its checksum:

- macOS: `shasum -a 256 FILE`
- Windows, in PowerShell: `Get-FileHash FILE`
- Linux: `sha256sum FILE`

## License

Lean4Proof is licensed under the [Apache License 2.0](LICENSE). The licenses of the open-source software it includes are in `THIRD-PARTY-NOTICES.txt`, which ships inside the app.
