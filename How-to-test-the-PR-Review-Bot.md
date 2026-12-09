The PR Review Bot automatically reviews code changes in this repository.
It runs when a pull request is opened, receives new commits, or is reopened.

## Test the bot

1. Create a branch from `main`, for example `test/pr-review-bot`.
2. Make a small code change, commit it, and push the branch to GitHub.
3. Open a pull request from your test branch into `main`.
4. Open the **Actions** tab and select **PR Review Bot**.
5. Click the latest run to see whether it finished successfully.
6. Return to the pull request and check **Conversation** and **Files changed** for review feedback.

## If you don't see feedback

- If the run is still in progress, wait for it to finish.
- If the run failed, open the failed step in **Actions** and read the error message.
- If the run passed, check the job log to see what the bot reported.