# Publish your lab guides

This starter contains a sample three-minute lab and a template for your own guides. Participants can read and copy text without an account. You edit the source files through your GitHub sign-in. The free setup uses a **public** repository, so its source files are public as well.

## Publish for the first time

1. Sign in to GitHub and create a **Public** repository named `lab-guides`. Turn on **Add a README** so the repository starts with a branch.
2. Extract the ZIP on your computer. In the repository, choose **Add file → Upload files**. Drag the extracted **`docs` folder** into the upload area as a folder. The upload should include `docs/index.html`, `docs/_config.yml`, `docs/_labs/`, `docs/_layouts/`, and `docs/assets/`.
3. Choose **Commit changes** to save to your default branch, usually `main`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select the branch from step 3 and the **`/docs`** folder, then click **Save**.
5. When the deployment finishes, open **Visit site** in the Pages settings. Share that address with participants. A repository named `lab-guides` normally publishes at `https://YOUR-USERNAME.github.io/lab-guides/`.

[GitHub’s publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Edit a guide

Open `docs/_labs/lab-notes.md` in your repository and select the pencil icon. Edit the text and choose **Commit changes** on the publishing branch. GitHub rebuilds the site. The participant link stays the same when you keep the filename.

[Editing files in GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

## Add your own lab

1. Open the `lab-template.md` from the ZIP in a text editor and copy its contents.
2. On GitHub, open **`docs/_labs`**, then **Add file → Create new file**. Use a filename such as `first-workshop-exercise.md` and paste the template.
3. Fill in the title, duration, summary, and steps. `order` controls the guide’s position on the home page. Use numbers such as `10`, `20`, and `30` to leave room for new guides. If your title or summary includes a colon followed by a space, wrap the whole value in double quotes.
4. Keep the three dashes above and below the guide details. Wrap commands or text samples in triple backticks as shown in the template. Each block gets its own **Copy** button.
5. Commit the file to the publishing branch. The new guide is added to the home page automatically.
