# Opening Codespaces
In the code tab of the repository. Click the branch dropdown on the left, usually main will be the current selection. We want to switch our selection to be our new branch that we want to edit so pick that one.
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/af8989d5-76cd-400e-83f0-620140fa6204)

Then in the green dropdown labeled `Code` is where we can open a codespace. This is how we will be editing the code without using other programs like VSCode. Go to the codespaces tab and click the plus icon to create a new codespace and it will automatically use the branch we have selected. You can hace 2 codespaces at a time.
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/07af90c1-5add-4c7d-acc7-49e4762c9719)

# Set up Environment
Allow github to do most of the work, it will install the required packages for you. There will be a popup that there are recommended extensions. You will want those extensions installed as well.
![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/da645e53-ad1e-420a-b06a-224f1bab5b1c)

Now you are pretty much ready do edit files as you please. Some helpful commands can be found in the `Makefile` in the main directory. All of these commands can be called by typing `make command` in the terminal i.e. `make spellcheck`.

```makefile
# Removes all installed packages and dev builds
clean:
	rm -rf ./node_modules ./dist ./.next

# Installs everything required for the environment
install:
	@npm install -g cspell@latest
	@npm install

# Checks for some general code clarity and issues
lint:
	npm run lint

# Checks all files for misspelled words
spellcheck:
	cspell .

# Keeps the files literally "prettier" by formatting them consistently
prettier:
	npx prettier . --write

# Builds the project in production format
build:
	npm run build

# Runs the application locally to be able to view the website as it would in production based on the current code
run:
	npm run dev

# Automates the actions needed to commit and push changes, this should only be used when you are confident in the changes being pushed
# syntax: make git-commit --message='update content'
git-commit:
	@git add .
	@git status
	@git commit -m "$(message)"
	@git push
```

## Using the terminal
The terminal is located at the bottom window alone with Output, Problems, and Comments. Most of the time we will only need the Terminal:

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/eac82714-b703-4a76-a595-e066d21824cf)