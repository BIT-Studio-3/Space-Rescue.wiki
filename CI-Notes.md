I have started working on a CI action that automatically handles the release of our game when a branch is pushed into main.
I have been working in a fork of the project repo - https://github.com/ChaseBENNC9/Space-Rescue 
### Research
- https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions 
- https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/
- https://game.ci/docs/github/getting-started
## Basic Workflow
- Using Github actions I created a new file found under .github/workflows called main.yml 
- firstly theres the title which is Build and release project 
- under the name theres the on: statement which is what is going to activate this workflow 

```
on:
  pull_request:
    types:
      - closed
    branches:
      - main
```
- This is saying the workflow will only activate when a Pull_Request directed to main is closed - at this point closed means closed or merged
- Next There's two 'jobs' of the workflow 

### Build my Project
- In The Build section there's some 'main' components and a couple smaller ones that I won't go into detail for
- Check if PR was merged: does exactly that it just makes sure the closed pull request was actually merged to the main branch 
If the if statement returns false the workflow will return an error message and will not continue.
- Checkout: This will checkout the repo to the workflow runner. which is hosted by github
- Build: This is part of the Game-CI stuff. It takes the unity project and actually builds the project for a specific platform: Windows and puts it inside a build folder. This Usually takes between 4 - 5 minutes. 
- Upload Artifact: Takes everything in the build folder and uploads it to something called an artifact that i have called build so a later job can use it. 
- Before the job is finished the runner clears everything 
### Release project
- This job is specified as needing the build job. So It will not run unless the first job is successful 
- Download Artifact: Downloads the build artifact that was uploaded earlier
- Now the only things inside the runner is the required files for building the game 

- The ZIP action will add everything to a zip archive called build.zip
- There's a check to ensure the zip was created successfully and then it is moved to the release folder 
- A body.md file is created and the body of the PR is stored in the file 
- Bump version and push tag: Takes the latest release tag and increased it by the specified bump which can be part of a commit or a set default
    - Default_bump: To keep consistency I've set this to Minor which means each it will follow what we've done earlier 1.4 - 1.5 etc. Usually it would take information in the commit but it should work for now.
- Create release: Creates a new release using the created tag from the previous step, the bodyFile is set to body.md to have the changelog placed in the body of the PR.
- Upload to release
    - Uploads a file to the created release by using the link that was created
    - the file is the build.zip that was created and it is uploaded with the name build-tag.zip "build-v1.5.0.zip"


### Secrets
Secrets are hidden values that are stored in the repo. 
![image](https://github.com/BIT-Studio-3/Space-Rescue/assets/104808214/e02875e8-5c86-411d-8498-03c770502d42)
- Repo Settings > Secrets and variables > Actions
- To work this workflow needs the following. (Secrets cannot be viewed once they have been set, you can change them but the value is completely encrypted.
- UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }} 
    - A License file from unity. I have created one that should still work for this repo
- UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
- UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
    - the email and password of the unity account used to make a build of the unity game - I will keep using my info incase the license requires my account

- Github token: This is a special key that the workflow can use to be able to modify content in the repo, there is a default token that already exists or a new one can be created that is valid for a certain amount of time that can be added to the repo secrets file. I will add info on how to create these if we require more at some point. Some actions use the github one and others allow you to specify one
![image](https://github.com/BIT-Studio-3/Space-Rescue/assets/104808214/dc014eef-e908-4abb-bb92-43fc448de32f)
The GitHub token can be given write and read permissions to allow most actions to work properly


## Instructions

1) Create a pull request from staging to main 
2) Add the changelog to the body of the Pull Request.
4) After approval merge the Pull Request. 
5) Under Actions a new workflow should have started you can select it to see how long it has been operating and current info
6) Once the job is finished, Check the Releases, a new release should have been created with your provided body and a build of the game.  
- **NOTE: The Build Job may take roughly 4.5 minutes You don't need the tab open for this to continue**
# Build and Release Workflow
This workflow is run when the staging branch is merged into main. First It builds a copy of the game, then it uploads the files into a GitHub artifact which is a file that can be used between different jobs. The release job downloads the artifact and archives it into a .zip file. The .zip is renamed to match the latest version and a new release is created for the repo. This release will be given a new tag based on the title of the merged PR. and the body of this release will be given the body of the PR. The .zip is then uploaded, and the release is published.
# Code Validation workflow
This workflow is run automatically every time a commit is pushed to a branch. It detects any extra whitespace in the .cs files and removes it and then commits and pushes the change.
# Automated Tests
The Automated Test workflow is run when a branch is merged into staging, it runs through all the edit mode tests and ensures they all pass. A play mode option is also run but due to limitations there is not currently any play mode tests, so it just passes it as 0/0.  
