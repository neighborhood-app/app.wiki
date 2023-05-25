A workflow is a configurable, automated process that will run one or more 'jobs', in a dedicated 'container' or 'container' like environment, when certain events are triggered.
The core of setting up automated workflows on our repository is a `YAML` file located at `./github/workflows`.  
That is where we can define all the jobs that we want to run when certain events are triggered. I won't go into details regarding the implementation (it's quite straightforward, but it requires a bit of research depending on what you want to implement). I found these resources along with a few google searches enough to get started.  
https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions
https://fullstackopen.com/en/part11
https://docs.github.com/en/actions

After the workflow is defined we also need to go inside the github repository settings in order to make sure that pull requests can't pass unless the workflows that we want run successfully:
1. Navigate to the Settings tab, and in the Branches section, click on the `edit` button to the right of main
![Branches](https://github.com/neighborhood-app/app/assets/40914437/5ccfaa1c-ce84-40e6-b5a4-7e172f677f8b)
2. `Require status checks to pass before merging` must be checked and in the search bar we must enter the actions that we want to run in order to be able to merge a pull request.
![Settings](https://github.com/neighborhood-app/app/assets/40914437/f5ecaf84-df86-4a61-a485-5aa3d8b2ca92)


