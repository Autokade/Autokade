# Setting up the profile README

GitHub shows this README on your profile only if it lives in a public repo named exactly like your username: `Autokade/Autokade`.

## 1. Create the repo and push the files

Create a public repo called `Autokade` on GitHub first (leave it empty), then in WSL:

```bash
cd /path/to/your/code                       # go to the folder where you keep your projects
unzip ~/Downloads/Autokade-profile.zip      # extract the files from this package into ./Autokade
cd Autokade                                 # move into the extracted folder
git init                                    # turn the folder into a git repo
git add .                                   # stage README.md, assets/ and .github/
git commit -m "Profile README"              # save the first commit
git branch -M main                          # name the branch main
git remote add origin https://github.com/Autokade/Autokade.git   # point at your profile repo
git push -u origin main                     # upload everything to GitHub
```

## 2. Turn on the snake

1. Open the repo on GitHub, then **Settings → Actions → General → Workflow permissions**, and choose **Read and write permissions**.
2. Go to the **Actions** tab, pick **generate-snake** and click **Run workflow**.
3. After about a minute an `output` branch appears and the snake shows at the bottom of the README.

## 3. Edit the custom graphics

The banners and cards in `assets/` are plain SVG files. Open one in any text editor to change a word or a colour.
GitHub caches images, so a change can take a few minutes to show.
