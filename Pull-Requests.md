# Pushing your changes to Production

## Creating the pull request
Anytime you commit changes to a branch, github will create an alert box for quick access in creating pull requests.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/2812cf30-fb09-467c-a59a-ade4b5f55648)

If you do not see this, you can also go to all the branches in the repository.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/d05367b7-2d62-46f2-86ae-dda4e0c262e2)

In this page you can find your branch that you added changes to, go to the action menu and create the pull request.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/aba8d4fa-8d19-4490-bf50-1ac590b598f6)

Be sure to add the issue number by `Resolves: #` so that the issue automatically resolves when you complete the request. The name of the pull request can also be changed to summarize the changes being pushed to main.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/c349353a-f431-4f46-8ddc-eea8d6351e30)

## Checking that the request contains all the desired changes

### Files changed
Check that the files changed section has the correct changes that you wanted. Green is lines added, Red is lines removed.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/6bb3c535-bcfa-4a6f-92d8-1d9a69004c61)

### General Checks
If you are a code owner of the files you edited than you can bypass these blockers. But it should still be checked, just in case.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/3ffb3eff-e919-4cd1-811a-fde3a77a7c40)

If you are not a code owner you will need an approval from one so add one as a reviewer.

In the above image we see that there is a check that failed, there are 3 checks in the job. Linting, Prettier, and CSpell (the spellchecker). In this case we can look at the details and see that I had 1 spelling error.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/bcd8c239-a252-48da-ac84-4d8e0b219d88)

In this case the word just needs to be added to the dictionary for the codebase. In codespaces I can do as such:

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/6fec2725-dea5-4139-b719-ed7ffd56d181)

We want to run `make lint`, `make prettier`, and `make spellcheck` to see if there are any other issues. Be sure to stage any changes made by those commands.

### Squash and Merge
Once we have the checks passing and have the approvals we need we can now complete the request.

![image](https://github.com/DoodlePooge/maute2.0/assets/22328238/691bbc9e-6df5-486e-83af-0c9bc556bf8c)

Code owners can use the checkbox when bypassing checks.
