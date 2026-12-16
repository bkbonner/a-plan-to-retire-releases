# A Plan to Retire

**A privacy-first retirement planning, tax projection, and cash-flow forecasting application.**

All financial data stays locally on your device.

## Downloads

Get the latest release for your operating system from the [**Releases**](https://github.com/bkbonner/a-plan-to-retire-releases/releases/latest) page:

| Platform | Package | Install Instructions |
| :--- | :--- | :--- |
| **macOS** (Apple Silicon & Intel) | `A_Plan_to_Retire_<version>.dmg` | Open the `.dmg` and drag **A Plan to Retire** into **Applications**. |
| **Windows** (x64) | `A_Plan_to_Retire_<version>_Windows_Setup.exe` | Run the installer and follow the setup wizard. |
| **Linux** (Debian / Ubuntu amd64) | `A_Plan_to_Retire_<version>_Linux_amd64.deb` | Run `sudo apt install ./A_Plan_to_Retire_<version>_Linux_amd64.deb` |

## Verifying Downloads

Each release includes a `SHA256SUMS.txt` file. You can verify your download before installing:

- **macOS / Linux**:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  ```
- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash .\A_Plan_to_Retire_<version>_Windows_Setup.exe -Algorithm SHA256
  ```
