# Year Plan for WDCC Projects
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/4e961dba-3e19-4edb-a72e-926de769379a)

[[Requirements#Milestone_1]]

# Software to install

### REQUIRED: **Git<sup>1</sup>** - Version Control
[Download Git](https://git-scm.com/downloads)

Note for MacOS users: You may want to install Homebrew<sup>2</sup> first before you install Git
[Download Homebrew](https://brew.sh/)  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/2015971d-01f6-4a25-8c9d-eba375b2e42b)  

Steps for installing Homebrew by Yash:
1. First open Terminal on your laptop
2. Copy this into your terminal space: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
3. It should ask you to enter your laptop login password
4. It will now install homebrew
5. Once installed, read Terminal, it should prompt you to type something along the lines of `brew help`
6. Let that run its course, after this, you are now able to install git by entering `brew install git`

### REQUIRED: **Astro<sup>3</sup>** - Front-end Framework
Astro will be installed in the repository, once you run `npm install`. To parse the syntax, an extension called 'Astro' can be installed through 'Extensions' on Visual Studio Code to view the syntax.

### REQUIRED: **Node<sup>4</sup>** - Back-end Framework for server-side JavaScript
[Download Node](https://nodejs.org/en/download)

### HIGHLY RECOMMENDED: **GitHub Desktop** - Allows you to make changes using Git without needing a Command Terminal
[Download GitHub Desktop](https://desktop.github.com/)

### OPTIONAL: **Houston Theme on VS Code** 
Houston watches you code and you get some cool colours too!

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/c787a03e-8d85-44cf-a661-0b07fd940af2)

# Ticket Lifecycle

_The PM and TL will be in charge of creating most of the tickets as time passes, but once we get the base requirements up and going, we are open to hearing any ideas for future tickets. :)_

## How to work on a ticket

If any of these terms are new to you, please refer to the FAQ at the bottom of this page. 

### Step 1. Making the Ticket
On Jira, a ticket<sup>5</sup> will be assigned to you in the To-Do column, in Jira<sup>6</sup>. This task represents a task for you to complete in the next sprint cycle. For this example, we have the ticket 'Add Houston to the README'.   

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/67ef84ba-af82-4f9b-8374-9251ca6d6a48)

### Step 2. Making a Branch
To work on the ticket, you can create a branch<sup>7</sup> in GitHub that is linked to it.   
Important: **You must include the issue key in the name of the branch\* to link it to the Jira ticket**.  
  
In this case, it would be `ORAKEI-3`. One common way to do this is using `git checkout` on the Command Line, for example, `git checkout -b ORAKEI-3-<branch-name>` where `<branch name>` is whatever you want to call the branch.
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/ada04a5c-8d84-4e13-a2ed-c8e39a452bae)

_*Note that the branch name cannot have spaces, instead use dashes ('-') to separate words._

### Step 3. Making Commits
You will now be looking at this branch. Once you make your changes on your branch, you can make commits and **add the issue key to the name of your commit**. This will allow any commits to be seen within the associated Jira ticket. You can use GitHub Desktop, Visual Studio Code, or the Command Line to make your commits. I will use Visual Studio Code's built-in committing system for our example.  
  
**Remember always to PLEASE COMMIT YOUR CHANGES OFTEN to your branch!** _(We don't wanna lose our progress here. This will also show the project execs that we're being productive ;) )_  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/10eee0f2-24ce-4383-ab86-d08313d759e0)  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/397c2d56-5cf1-4b8c-aee7-859e5aae6637)

You can commit using the Command Line with the command `git commit -m "commit message"`.   
For example, the commit message could be `git commit -m "ORAKEI-3 feat: Added Houston to the README"` where feat stands feature, meaning we added a _'feature'_ to the program.

GitHub Desktop makes it easier, with just the click of a button:
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/ed13abc9-ff8d-43bf-83a6-2f622ba5c3d1)

You may move your ticket from the To Do column to the In Progress one during this stage. 

Note: If you want to use the command line to publish your branch, you can use this command: `git push -u origin <branch>`.  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/4b9a1fb5-f132-4d2a-85c3-7ef2b7f42dc9)

If you did this step correctly, you should see a branch icon that you can hover over pop up in the corresponding Jira ticket.  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/51ff852e-bf8b-4d95-bdf8-6bbf83354789)

### Step 4. Make a Test

Tests are important for identifying bugs early on. Ideally, we want to test for most tickets to make sure the website is working correctly. We will be using Vitest for the unit testing of our project.

First, let's check out Jira. If you click on your ticket, you should be brought to this screen. Click on the option for testing and select 'Requires Testing.'

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/79097c36-d56a-4b3d-a5aa-db396209910d)
 
After that, you can drag that ticket to the 'In Testing' column.

Now find the folder `test` within the main directory of the repo, and edit `readme.test.ts`. Add some code at the end similar to this but with your name instead of Houston:
```ts
test('Houston is on the README', () => {
	expect(readMeText).toContain("Houston");
})
```

Now here comes the actual testing! In the command line, execute the following command: `npm run test`. If you've written your name on the README, and your test is valid, then you should see all passes.

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/35bbf4b8-c440-4e0e-b425-06aea9427f47)

**Make sure to commit your changes at this stage!** Use 'test' to specify that you worked on a test in this commit.

Example Commit Message: "ORAKEI-3 test: Tested Houston was in the README"

### Step 5. Pull Request
Once you've finished your ticket, you can create a pull request<sup>8</sup> (or PR) on GitHub. First, navigate to the Pull request tab on GitHub and click 'New Pull Request.'

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/f8188a01-6aa4-4eb9-b76a-3ab6db3c3074)

This dialog box should pop up. Please select the branch you were working on.

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/fb396b66-9370-4f11-930e-9e3da1e9914d)

_Note: If you check Jira at this stage, you should now be able to see that the 'Branch' title on your ticket has now been renamed to Pull Request which is OPEN._  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/e9fb3e23-30d2-4fb5-87c7-c88a9b358497)

Once someone has reviewed your changes, they can approve the pull request by merging it. For our team, we want at least one other person than the person/people who developed on the branch to approve the pull request. This allows us to check for any possible coding mistakes or errors in the branch, through peer reviewing.  

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/0a20102c-bb57-4a31-b67f-bec07f8e50fb)
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/03491dcd-b752-4ceb-990c-228d8c2f7295)

After your pull request has been reviewed and merged, you should now be able to see the changes on the ticket in Jira. If you hover over the pull request icon, it should now say MERGED.  
![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/1418a95d-c5a0-44dc-906a-2b9d1dd82c8c)

Please move this ticket to the Done column.

### Step 6. Celebrate!
Congrats!! You have successfully made changes to the repository! Houston is pleased with your work :)  

![image](https://github.com/UoaWDCC/youth-of-orakei/assets/55444457/cad61141-6ad9-4c25-b75c-eae41385b73c)

# FAQs

1. What is Git?
> This is a version control system, used for tracking changes within a file system. It works through a repository (or "repo") containing all the project files and the revision history.

2. What is Homebrew?
> Homebrew is a package manager for MacOS and Linux to help install software directly from the command line.

3. What is Astro?
> It is a static site generator, or in other words, a framework that loads pre-built HTML and CSS. It is relatively new framework, designed for making content-heavy sites that run quickly and smoothly.

4. What is NodeJS?
> It is a JavaScript framework that allows JavaScript to be run on the web application's server side. It can handle requests from the browser and formulate some responses, such as an HTML page or CSS files. It is often used in a full-stack workflow with frameworks such as React, Vue, or, in our case, Astro.

5. What is a ticket?
> This is a task assigned to someone to compartmentalize development. It helps us prioritize tasks based on urgency or tags and gives us a clear picture of what parts of the program require work, are in progress, or are finished.

6. What is Jira?
> It's a system for tickets developed by Atlassian. Many Agile teams use Jira to manage workflow for task management.

7. What is a branch?
> It is a contained area of the repository where you can implement and test new features without directly modifying someone else's files.

8. What is a pull request?
> It is a proposal to merge one branch into another. Other developers can review the changes and make comments before taking those changes and merging them with another branch. We would want to pull request one branch into the main branch for most changes.  

9. Can I use GitHub Desktop to do most of this?
> Yes, you are free to commit, pull and push in whatever way you see fit. This command line stuff is just good to know for any general project :)


