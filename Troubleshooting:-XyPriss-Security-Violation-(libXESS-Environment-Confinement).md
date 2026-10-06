# Troubleshooting: XyPriss Security Violation (libXESS Environment Confinement)

<img width="1101" height="587" alt="image" src="<img width="1101" height="587" alt="666878012-5a59d0ca-7d3f-42e4-8d4d-7cfba3a031eb" src="https://github.com/user-attachments/assets/c4b2f448-55ce-49c5-8aa4-3e2839bc7f80" />" />

## Error Summary
When attempting to execute a XyPriss server instance directly (e.g., using `node`, `ts-node`, or standard package runners), the application crashes immediately with a **Critical Security Violation / Emergency** payload.

### Log Output Examples
```text
ERROR [XHSC] ❌ [XyPriss Security Violation] XyPriss Security Violation: libXESS environment confinement is mandatory.
Applications must be launched through the official XFPM CLI (e.g. 'xfpm run', 'xfpm dev', 'xfpm start').
Unconfined direct runtime execution exposes secrets to host disk leaks and is strictly prohibited.
```

```text
[EMERGENCY:SERVER] Uncaught Exception XyPriss Security Violation: libXESS environment confinement is mandatory.
XessShieldRequiredError: XyPriss Security Violation: libXESS environment confinement is mandatory.
```

---

## Cause of the Error
This error occurs because **XyPriss enforces mandatory security isolation via `libXESS` at boot time**. If the `guardsRunner()` sequence detects that the process was started outside of the official **XFPM CLI** environment, it aborts execution to protect environmental secrets from exposing or leaking to the host disk.

---

## Solutions

### Solution 1: Use the Official XFPM CLI Commands (Recommended)
Do not invoke runtime engine files directly with raw Node commands. You must spin up the server environment exclusively through **XFPM**.

Replace your entry execution commands in your terminal or `package.json` scripts with the following:

* **For Development:**
  ```bash
  xfpm dev
  ```
* **For Testing/Execution:**
  ```bash
  xfpm run
  ```
* **For Production Environments:**
  ```bash
  xfpm start
  ```

---

### Solution 2: Fix Outdated or Unsupported XFPM Tooling
If you are already attempting to use `xfpm` commands but still encounter this restriction, your local engine framework version is likely outdated or unsupported by the current codebase configuration. 

Follow one of these methods to upgrade your runtime tools:

#### Option A: Forced CLI Engine Upgrade (Fastest Local Fix)
If your locally installed version of the manager supports self-upgrading flags, execute a forced local pipeline sync:
```bash
xfpm upgrade -f
```

#### Option B: Clean Core Reinstallation (Linux / macOS)
To pull down the latest stable automated shell installer directly from the project's network node, pipe the distribution runner payload through Node:
```bash
curl -sL https://xypriss.nehonix.com/install.js | node
```

#### Option C: Clean Core Reinstallation (Windows Power Shell)
For Windows-based environments, use an equivalent retrieval call to fetch and initialize the environment framework scripts:
```powershell
invoke-restmethod https://xypriss.nehonix.com/install.js | node
```
*(Alternatively, copy and download `install.js` from the URL asset pool and run `node install.js` manually within your system command line).*
