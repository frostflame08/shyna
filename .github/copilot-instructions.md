## GitHub save workflow

- After completing and validating a requested code change in this repository, commit the task-related files and push the commit to the current branch without asking for confirmation.
- The live GitHub Pages site deploys from `main`. For changes intended to appear on the website, also fast-forward-publish the same commit to `origin/main` after verifying that remote `main` is an ancestor of the task branch, then confirm the Pages deployment. Do not claim the website is updated until deployment succeeds.
- Do not include unrelated pre-existing changes in a commit. If unrelated or unexpected changes make it unclear which files belong to the task, ask before committing.
- Do not push changes when required validation fails or when the push would overwrite or conflict with remote work; explain the issue instead.
- Read-only tasks do not require a commit or push.
