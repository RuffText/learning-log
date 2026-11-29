# Baseline diagnostic — Week 1

**Timebox: 30 minutes.** No tutorials, no AI, no docs on the first attempt.
If a task blocks you for 5 minutes, write down what you tried and move on.
This is not a test to pass. It tells us what to skip.

After the 30 minutes, you may use `man` pages or docs to finish a task.
Mark the result as **with hint** if you did.

Record results as: **alone** / **with hint** / **couldn't**.

## 1. Permissions (7 min)

Create `scripts/hello.sh` that prints one line. Make it non-executable:

```bash
chmod 644 scripts/hello.sh
```

Then try to run it as `./scripts/hello.sh`.

- Fix it so `./scripts/hello.sh` runs.
- Explain the difference between `chmod +x hello.sh` and `bash hello.sh`.

## 2. Processes (7 min)

Start a long-running process in the background (for example `sleep 600 &`).
Find its PID, inspect it, then stop it.

- Commands used:
- What `&` changes:
- What signal `kill` sends by default:

## 3. Broken Bash (8 min)

Create `scripts/backup.sh` with this content, then make it work:

```bash
#!/usr/bin/env bash
# Copy .txt files from a source directory into a backup directory.

src=$1
dst=$2

if [ -d $src ]
  echo "Source: $src"
  mkdir -p $dst
  for f in $(ls $src/*.txt); do
    cp $f $dst
  done
fi
```

- Install shellcheck if missing: `sudo pacman -S shellcheck`
- Run `shellcheck scripts/backup.sh`. Fix every warning you understand.
- Run it with no arguments, with a missing source directory, and with a normal directory.
- List the bugs you found:

## 4. Merge conflict (8 min)

Create `conflict.md` with one line of text. Commit it on your current branch.
Then, using Git:

1. Create a branch `conflict-a`.
2. Change that line and commit.
3. Switch back to the first branch and change the same line differently. Commit.
4. Merge `conflict-a` into it.
5. Resolve the conflict, commit the merge, delete the branch.

- Commands used:
- What `<<<<<<<`, `=======`, and `>>>>>>>` mean:

## Results

| Task | Result | Notes |
|------|--------|-------|
| 1. Permissions | | |
| 2. Processes | | |
| 3. Broken Bash | | |
| 4. Merge conflict | | |

## Summary

- I already know:
- I need to learn first:
- I guessed my way through:
