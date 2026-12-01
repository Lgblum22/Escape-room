# Escape the Never-Ending Policy Meeting

You’re a healthcare policy analyst with a cold coffee and an agenda that keeps growing. Solve the approval maze, the office crossword, and the five-letter password to escape.

## Play locally

Open `public/index.html` in a browser. The game is one HTML file with embedded CSS and JavaScript. It works offline and saves progress in the current browser when browser storage is available. **Start over** clears the current game.

After an escape, select **Play next round** to rotate to the next of three built-in sets. Each set has a different maze, crossword, and password. The victory messages and the chair’s sticky notes have their own rotations.

## Deploy to GitLab Pages

1. Add `.gitlab-ci.yml`, `public/`, and this README to the root of a MITRE GitLab project with Pages enabled.
2. Merge the changes into the default branch. In **Build → Pipelines**, check that `deploy-pages` succeeds. The job uses the MITRE shared `pages-no-cui` runner. If it stays pending, check that instance runners are enabled under **Settings → CI/CD → Runners**.
3. Open **Deploy → Pages** and copy the URL listed there. Check the Pages access setting for the intended players before sharing the URL.

[GitLab Pages setup](https://docs.gitlab.com/user/project/pages/getting_started/pages_ci_cd_template/) · [Pages access controls](https://docs.gitlab.com/user/project/pages/pages_access_control/)

The pipeline publishes `public/` directly. It has no app build step, client routes, absolute asset paths, or browser-visible configuration. It works at a Pages domain root or a project subpath.
