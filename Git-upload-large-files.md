- [Git Upload Large Files](#git-upload-large-files)
  - [Download and Install Git LFS Extension](#download-and-install-git-lfs-extension)
  - [Track Large Files](#track-large-files)
  - [Add .gitattributes File:](#add-gitattributes-file)
  - [Add and Commit Files](#add-and-commit-files)
  - [Push to Remote Branch:](#push-to-remote-branch)


## Git Upload Large Files

### Download and Install Git LFS Extension

```bash
git lfs install
```

### Track Large Files

Use the git lfs track command to specify which files should be tracked by Git LFS. Replace <file_name> with the name of the file you want to track. If you need to track all files within a folder, use git lfs track <folder_name>/*.

```bash
git lfs track <file_name>

#or for folders

git lfs track <folder_name>/*
```

### Add .gitattributes File:

```bash
git add .gitattributes
```

### Add and Commit Files
   
Use git add to stage the files you want to commit. Replace <files> with the specific file names or paths you want to add.

```bash
git add <file_name>
git commit -m "Add <file_name>"
```

### Push to Remote Branch:

Push your changes to a remote branch using git push. Replace origin with your remote repository name and branch with the name of the branch to which you want to push your changes.

```bash
git push origin branch
```