This page is informations about modifications for the project.

## Adding modifications

If you're a current collaborator who wants to update the website, you need to add issues with the following name :

```
ELEMENT // Type of addition/modification

example :
BOARD // responsive
```

You MUST add the `TODO` label to your issue and link it to the github project named `chess 2 web` !

If you're not a collaborator, use the issue system in a normal way.

## Submiting modifications

This part is for collaborators only.

In order to submit modifications you need to follow this guideline precisely : 

1. Assign yourself to the corresponding issue. Also move the card in the `In progress` column in the Projects tab.
2. Create a new branch with the following name : `ELEMENT-type-of-modification-NumberOfTheIssue`. Example : `BOARD-test-responsive-2`
3. Fetch the repository using `git fetch`, move to the branch and do the modifications.
4. Commit and push your modifications. Use the pull request system to ask to submit your issue, use the label `TO CHECK`, link the pull request to the project `chess 2 web` and assign a tester/admin for validation (please make sure you linted your file correclty using ESlint).
5. If the modifications are valid, the admin will close the issue and do the pull request, else he/she will reassign you with the updates to perform in the comment of the issue.
