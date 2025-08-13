# Git Meta — Preserve Owner, Group, Permissions, and Modification Time in Git

## Description
A set of scripts that allows you to store file and directory metadata in Git:
- **Owner** (UID/username)
- **Group** (GID/group name)
- **Permissions** (including `suid`, `sgid`, and `sticky`)
- **Last modification time** (`mtime`)

On commit, the data is saved. On `checkout` and `merge`, the data is restored.

---

## Repository Initialization
```bash
git init -b <branch_name>
```

---

## Installation
1. Copy the `.git-meta` folder to the root of your repository.

2. Install the hooks:
```bash
cp .git-meta/githooks/pre-commit .git/hooks/pre-commit
cp .git-meta/githooks/post-checkout .git/hooks/post-checkout
cp .git-meta/githooks/post-merge .git/hooks/post-merge
chmod +x .git/hooks/pre-commit .git/hooks/post-checkout .git/hooks/post-merge
chmod +x .git-meta/git-meta-save .git-meta/git-meta-restore
```

---

## Usage
Typical workflow:
```bash
git add . -v
git commit -m "<description>"
```

- On **`git commit`**, hooks automatically save the owner, group, permissions, and `mtime` of **all changed files and directories** to `.git-meta/metadata.txt`.
- On **`git checkout`** and **`git merge`**, these attributes are restored.

---

## After `git clone`
On a new machine, restore the hooks and make them executable:
```bash
cp .git-meta/githooks/* .git/hooks/
chmod +x .git/hooks/*
chmod +x .git-meta/git-meta-save .git-meta/git-meta-restore
.git-meta/git-meta-restore
```

---

## Notes
- Changing file and directory owners requires **root** privileges or the appropriate **capabilities**.
- If the username or group name is missing on the target system, numeric UID/GID will be used.
- The `.git-meta` folder and `metadata.txt` file must be committed to the repository.
- The scripts also save **directories**, so their permissions are preserved when restoring.
