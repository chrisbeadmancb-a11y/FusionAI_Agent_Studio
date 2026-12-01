# Set up VS Code for Oracle Fusion AI Agent Studio

Use one prompt to have Codex prepare your Windows laptop for the Fusion workshops. You’ll finish with Visual Studio Code (VS Code), the Fusion AI Studio, Codex and Codex Audio extensions, and a folder containing Oracle’s skills and sample apps. You’ll connect to your Fusion environment in the authentication lab.

Allow **20 minutes**. You’ll need internet access, permission to install software, an account with Codex access, and working copies of Node.js and npm from the previous lab. [Install Node.js on Windows](../../install-nodejs-windows/)

## Open Codex on your laptop

In File Explorer, open **Documents** and create a folder called `Get Building`. If you already have this workshop folder, open it. Start Codex in that folder using either option below. A local session lets Codex install software on this laptop.

- **Desktop app.** In the Windows ChatGPT desktop app, open **Codex**, choose **This computer** or **Local**, and select `Get Building` for a new chat. [OpenAI’s guide to local sessions](https://learn.chatgpt.com/docs/environments/modes)
- **Command Prompt.** With `Get Building` open in File Explorer, type `cmd` in the address bar and press **Enter**. Run `codex`. If Windows does not recognise it, run `npm install -g @openai/codex`, then run `codex` again. On first use, select **Sign in with ChatGPT**, complete the sign-in in your browser and return to Codex in the terminal. [OpenAI’s Codex CLI guide](https://github.com/openai/codex#quickstart)

## Run the setup prompt

Select **Copy** on the prompt below. Paste it into the **Codex chat** with **Ctrl+V** and press **Enter**. You can also [open the prompt as plain text](../fusion-ai-studio-setup-prompt.txt).

```nohighlighting
<copy>[](include:setup_prompt)</copy>
```

Review the installation request in Codex and any installer dialogs on your laptop. When Codex gives you the workspace path and asks you to check VS Code, keep the chat open and continue below.

## Check the installation in VS Code

1. Switch to the VS Code window that Codex opened. If you need to open it yourself, launch **Visual Studio Code** from **Start**, choose **File → Open Folder** and use the workspace path from Codex. In **Explorer**, look for `.agents/skills/aistudio/SKILL.md` and the `aiapps` folder.
2. Press **Ctrl+Shift+X** to open **Extensions** and type `@installed` in the search box. Look for **Fusion AI Studio**, **Codex** and **Codex Audio**. Codex Audio may have been installed automatically with Codex. [Codex Audio in the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=openai.codex-audio)
3. Under **Terminal → New Terminal**, use the dropdown beside the **+** button to open a **Command Prompt**. Run `node --version` and then `npm --version`. Each should print a version number in this VS Code window.
4. Press **Ctrl+Shift+P**, type `Fusion AI Studio`, and look for **Fusion AI Studio: Configure Authentication** in the results. Press **Esc** when you see it. Save the workspace path for the authentication lab. [Oracle’s 26D installation guide](https://github.com/oracle/fusion-ai-studio/blob/release-26D/how-to/install-and-use-fusion-ai-studio-CLI_vscode-codex.md)
5. In the same Codex chat, reply with the two version numbers, the extensions you saw, and whether the Fusion command appeared. Codex will summarise the checks and flag anything that still needs attention.

## If a check fails

**Node.js works in Command Prompt but VS Code cannot find it.** Save your work, close all VS Code windows, then reopen the editor from **Start**. Open a fresh integrated **Command Prompt** and repeat the two version checks.

**An extension is missing.** Return to the same Codex chat, tell it which extension is missing, and ask it to repeat that installation check. If Codex identifies an organisation policy that blocks installation, show the reported message to your facilitator.
