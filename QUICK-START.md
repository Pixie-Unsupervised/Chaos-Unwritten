# Quick Start — Chaos Unwritten

**Secure relationships. Unpredictable worlds. Your story.**

You'll need Windows 11 x64, a web browser and an AI provider key for generating responses. Everything else is included.

> **Compatibility:** This is an unsigned technical preview. If Windows security blocks it, stop. Do not disable or bypass your security protections.

## 1. Download & extract

- Visit [Releases](../../releases) and download the **Win.x64.zip** application archive.
- Right-click the downloaded ZIP and select **Extract All**.
- Open the extracted folder containing `Launch.cmd`.

Keep all extracted files together. The separate Third Party Source ZIP is not required to run the application.

## 2. Launch

Click the address bar in File Explorer, type `powershell` and press Enter.

Copy and paste this command into PowerShell:

```powershell
.\Launch.cmd
```

Press Enter and leave the window open.

Open your browser and visit the address displayed in PowerShell, normally http://127.0.0.1:3000.

## 3. Create your account

If the Gateway screen says owner setup is required:

1. Return to PowerShell, press **Ctrl+C** once and wait for the prompt.
2. Copy and paste these commands:

```powershell
$env:CU_STORAGE_MODE = 'standalone'
.\runtime\node.exe .\server\auth\cli.js init --env production
```

3. Confirm the displayed database location is correct before typing `yes`.
4. Follow the prompts to create your username or email and a password of at least 15 characters. Your password will be hidden as you type.

The default database location is:

```text
%LOCALAPPDATA%\Chaos Unwritten\production\chaos-unwritten.sqlite
```

Start the application again:

```powershell
.\Launch.cmd
```

Refresh your browser and sign in.

## 4. Connect OpenRouter

You can explore Chaos Unwritten without an AI provider. To generate responses, we recommend OpenRouter.

### Get your API key

Visit [OpenRouter](https://openrouter.ai/), create an account and generate a key on the [API Keys page](https://openrouter.ai/settings/keys).

### Protect your key

Wait for any active generations or backups to finish. Return to PowerShell, press **Ctrl+C** once and wait for the prompt.

Run:

```powershell
.\runtime\node.exe .\server\providerCredentials.js production openrouter
```

Enter your API key at the hidden prompt.

Copy the entire protected configuration line displayed by the helper.

### Save your key

1. Open File Explorer and paste this into the address bar:

```text
%LOCALAPPDATA%\Chaos Unwritten
```

2. Open `.env.production` using Notepad.
3. Paste the protected configuration line. Replace any existing assignment for the same provider rather than duplicating it.
4. Save and close the file.

If the file doesn't exist, create it in Notepad using **Save As**, select **All files** and name it `.env.production` without a `.txt` extension.

Keep both your original API key and protected configuration line private. Use the same Windows account to protect your key and run the application.

### Choose your model

Launch Chaos Unwritten again:

```powershell
.\Launch.cmd
```

Sign in, open **Settings**, check your provider status and create a model profile. Select that profile for your conversation.

## 5. Unleash the chaos!

Create a character. Start a story. See where it takes you.

**Finished playing?** Wait for active generations and backups to finish, press **Ctrl+C** once in PowerShell and wait for shutdown before closing the window. Closing your browser alone does not stop the application.

---

## Useful information

<details>
<summary>Using Gemini instead of OpenRouter</summary>

Follow the same provider setup instructions, but use your Gemini API key and this command:

```powershell
.\runtime\node.exe .\server\providerCredentials.js production gemini
```

Save the complete protected configuration line as described above. Keep unused provider keys blank.

</details>

<details>
<summary>Using a custom data folder</summary>

If you deliberately configured `CU_DATA_ROOT`, use that same setting in PowerShell before running the owner setup or credential commands.

Your `.env.production` file belongs in your custom data folder rather than the default location.

</details>

<details>
<summary>Troubleshooting</summary>

**Browser won't connect?** Check PowerShell and use the exact address and port displayed. This preview supports access from the same PC only.

**Port or database busy?** Check for another running instance and shut it down normally.

**Startup fails after adding an API key?** Check the configuration file location and protected assignment. Re-enter the key using the same Windows account, or leave the affected provider's value blank.

**Windows blocked the application?** Stop. Do not disable or bypass Windows security.

</details>

<details>
<summary>Privacy, provider costs and backups</summary>

Your stories and characters are stored locally. Information needed to generate responses is sent to your configured AI provider.

Chaos Unwritten is free, but AI providers may charge for generation. Check your chosen provider's pricing and usage limits.

Read the included **Maintenance & Recovery** guide and regularly back up anything you would be upset to lose.

</details>

## Need help?

Visit [GitHub Issues](../../issues) to report a bug or leave feedback.

Never share passwords, API keys, protected credential values or private conversations.

---

**Happy storytelling!**

Made with curiosity, creativity and questionable levels of supervision.

— Pixie Unsupervised
