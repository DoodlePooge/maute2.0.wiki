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
### UI Equivalent
## git push
### UI Equivalent
## git pull
### UI Equivalent
## git checkout
### UI Equivalent