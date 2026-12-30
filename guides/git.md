# Git: commit, push, pull

Think of a song session.

| Word | What it means | Studio version |
|---|---|---|
| **Repo** | A project folder that remembers every version | The session folder |
| **Commit** | Save a version with a note | "Save as: hook fixed" |
| **Push** | Send your commits up to GitHub | Upload the session |
| **Pull** | Bring new commits down to your computer | Download the latest session |
| **Branch** | A separate copy to try things on | An alternate mix |
| **Pull request (PR)** | Ask to add a branch to the main version | "Approve this mix?" |
| **Merge** | Say yes to the pull request | It goes on the album |
| **Fork** | Your copy of someone else's repo | Your remix of their project |

## Get a repo on your computer (once)

```bash
git clone https://github.com/YEAHMEL-INC-L-L-C/unimel.git
```

## Every day

```bash
cd unimel
git pull                          # start here: get the latest
# ...do your work...
git add .                         # choose what to save
git commit -m "Add new captions"  # save it with a note
git push                          # send it to GitHub
```

Run `git status` any time you feel lost. It changes nothing and tells you where you are.

## Two rules

1. **Pull before you start.** It avoids most conflicts.
2. **Never commit a password or API key.** On a public repo, treat it as stolen the moment it's pushed: cancel the key and make a new one.
