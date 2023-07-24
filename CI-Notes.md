I have started working on a CI action that automatically handles the release of our game when a branch is pushed into main.
I have been working in a fork of the project repo - https://github.com/ChaseBENNC9/Space-Rescue 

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

- The ZIP action will add everything to a zip archive
- 


