# Connect VS Code to Oracle Fusion AI Agent Studio

Connect the AI Studio CLI on your Windows laptop to your assigned Fusion environment. At the end of the lab, you’ll use `whoami` to check that the CLI is signed in as your workshop user.

Allow **15 minutes**. Have your workshop environment URL and Fusion sign-in details to hand. Use the project you opened in [Set up VS Code for Oracle Fusion AI Agent Studio](../../fusion-ai-studio-windows/).

## Open your project and choose OAuth

1. In VS Code, choose **File → Open Folder** and select the workshop project from the setup lab. In **Explorer**, check that you can see both `.agents` and `aiapps` at the top level. This folder is the **project root**.
2. Press **Ctrl+Shift+P**. Find and select **Fusion AI Studio: Configure Authentication**, then choose **OAuth / Token Authentication**.
3. If prompted for an environment URL, enter the base URL supplied by your facilitator. Leave the project open while you switch to your browser.

## Copy env.properties from AI Agent Studio

1. In your browser, open your assigned Fusion environment and sign in with your workshop account. Open **AI Agent Studio → Credentials → AI Studio CLI**.
2. Find the **env.properties** heading. Select the **Copy** icon (two overlapping squares) immediately to its right. This copies the entire block of settings for your environment. If you copy manually, select every line in the block and press **Ctrl+C**.

![The Credentials page with AI Studio CLI selected. The Copy icon is beside env.properties, above the six property names. All six values are redacted.](images/ai-studio-cli-properties.png)

The image shows where to click. Copy the values from your own Fusion browser tab.

## Save env.properties in VS Code

1. Switch back to VS Code. If the extension opened `env.properties`, check that it is in the project root. Otherwise, open the file from **Explorer**. If it is missing, right-click the project root, select **New File**, and name it exactly `env.properties`.
2. Paste the copied block into the file with **Ctrl+V**. If the file already contains a key from the block, such as `aistudio.fa-host`, keep the value you just copied and remove the older line for that key. Keep other settings, such as `aistudio.dev-mode`. Each key should appear once.
3. Press **Ctrl+S**. Check that the hostname in `aistudio.fa-host` matches your assigned Fusion environment. Keep the file on your laptop and its contents out of Codex chats and GitHub commits.

## Sign in and verify your account

In VS Code, choose **Terminal → New Terminal**. From the menu beside the **+** button, choose **Command Prompt**. Check that the prompt shows the project root. Copy this command into the terminal and press **Enter**.

```nohighlighting
<copy>node .agents/skills/aistudio/scripts/aistudio.js authenticate</copy>
```

Complete the Oracle sign-in in the browser using your assigned Fusion account. If the browser recognises your existing session, it may finish without asking for your password. Return to VS Code and wait for the command to finish successfully.

In the same terminal, run this command to identify the signed-in user.

```nohighlighting
<copy>node .agents/skills/aistudio/scripts/aistudio.js whoami</copy>
```

You’re ready for the next lab when the reported user matches your workshop account and the saved `aistudio.fa-host` points to your assigned environment. [Return to Get Building Labs](../../../)

## If you get stuck

**The AI Studio CLI tab or properties are missing.** Confirm you opened the assigned environment. Ask your facilitator to check CLI access for that environment and account.

**The terminal reports “Cannot find module”.** In **Explorer**, locate `.agents/skills/aistudio/scripts/aistudio.js`. Open the folder containing `.agents` as your workspace, then start a new terminal there. If the script is missing, return to the VS Code setup lab.

**You were given a blank project with only the CLI installed.** Initialise that project once from its root before choosing OAuth. The project from the preceding setup lab is already prepared.

```nohighlighting
<copy>node .agents/skills/aistudio/scripts/aistudio.js init</copy>
```

**The browser sign-in was interrupted.** Run the authentication command again and finish the sign-in before closing the browser tab.

**The CLI reports a different account.** In the project terminal, run the command below to clear the CLI session. Switch to your assigned account in the browser, then repeat `authenticate` and `whoami`.

```nohighlighting
<copy>node .agents/skills/aistudio/scripts/aistudio.js logout</copy>
```

[Oracle guide to configuring the VS Code project folder](https://docs.oracle.com/en/cloud/saas/fusion-ai/26d/aiaas/configure-the-vs-code-project-folder.html)
