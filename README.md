# portfolio

README: How to Deploy Your Portfolio on GitHub Pages

---

Step 1: Create a GitHub Repository

1. Go to [https://github.com/](https://github.com/) and log in.
2. Click on the “+” icon → New repository.
3. Name your repository something like `portfolio` or `<your-username>.github.io`.
4. Make it Public.
5. (Optional) Add a README.md file.
6. Click Create repository.

Step 2: Install Git on Your Computer (if not already)

* Download Git: [https://git-scm.com/downloads](https://git-scm.com/downloads)
* Install and set it up with:
  git config --global user.name "Your Name"
  git config --global user.email "[youremail@example.com](mailto:youremail@example.com)"

Step 3: Prepare Your Portfolio Files

1. Make sure your portfolio folder has:

   * index.html (the main page)
   * style.css (and any other CSS files)
   * JS/images if any
2. Organize all files in one folder.

Step 4: Initialize Git in Your Portfolio Folder

* Open terminal (or command prompt), navigate to your folder:
  cd path/to/your/portfolio
  git init

Step 5: Add Files and Commit
git add .
git commit -m "Initial commit"

Step 6: Link Local Repository to GitHub

* Copy the repository URL from GitHub (HTTPS recommended):
  git remote add origin [https://github.com/](https://github.com/)<username>/<repository-name>.git

Step 7: Push Your Portfolio to GitHub
git branch -M main
git push -u origin main

Step 8: Enable GitHub Pages

1. Go to your repository on GitHub.
2. Click Settings → Pages (on left sidebar).
3. Under Source, select Branch: main and folder / (root).
4. Click Save.
5. GitHub will give you a URL like:
   https://<username>.github.io/<repository-name>/
6. Open the URL in your browser to see your portfolio live.

Step 9 (Optional): Custom Domain

* If you have a domain, you can configure it in the GitHub Pages settings.
* Add a CNAME file in your repository with your domain name.

Your portfolio is now live on GitHub Pages!
