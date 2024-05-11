# Git Commands Overview
These are all the useful git commands for making changes to the project. There are ways to do these actions without the terminal that are showed as well.

## git status
`git status`: Shows the files that contain staged and unstaged changes. Staged changes will be in the next commit.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/492a9b0a-aa19-473e-a196-5ec22d3f4b11)

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/3afa413e-538d-4335-b81d-8f2b7913bdd7)

## git add
`git add [path]`: Adds unstaged changes in the path to become staged for the next commit.

Command Example: `git add .` Adds all unstaged changes (`.` is the entire directory, you can also use `--all`)

Command Example: `git add ./src/pages/Bryan.tsx` Adds changes from the file `Bryan.tsx` only

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/ba99a04a-6d39-4772-9d9f-b470ee132b91)


## git restore
`git restore [path]`: Reverts any unstaged changes. Anything that was edited in the path is lost permanently.

Command Example: `git restore .` Reverts all unstaged changes (`.` is the entire directory, you can also use `--all`)

Command Example: `git restore ./src/pages/Bryan.tsx` Reverts changes from the file `Bryan.tsx` only


### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/4714f70f-7640-41cf-ac6c-3ac97de651f0)


`git restore --staged [path]`: Puts staged changes in the path to become unstaged.

Command Example: `git restore --staged .` Unstage everything (`.` is the entire directory, you can also use `--all`)

Command Example: `git restore --staged ./src/pages/Bryan.tsx` Unstage changes from the file `Bryan.tsx` only

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/d4577b50-8d90-4247-9ae7-3d6830d03344)


## git commit
`git commit`: Commits the changes to the branch locally. These solidify the changes into the branch before further changes or pushing it to the repository.

Command Example: `git commit -m "update my content"` the tag `-m` stands for message. It's good to have a descriptive message that describes the changes made.

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/ebad4387-49e7-482c-8df2-29e26aab77bd)


## git push
`git push`: pushes all commits to the repository. This updates your remote version of the branch to match the local (the one you changed).

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/b5bdb6c9-eecc-4806-9c4f-eda36c40ef77)


## git pull
`git pull`: updates your local environment to match anything **new** from the remote version of the branch. You will likely never need this.

### UI Equivalent
Sync changes does a pull before pushing.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/e6aa5379-bcfb-44ee-9645-7e577255d040)


## git checkout
`git checkout [branch name]`: changes which branch you are making changes to. You will likely not need this unless you open a codespace on main or a different branch by accident.

### UI Equivalent
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/fafb90d8-18ad-480b-8742-5d83155a49a0)
