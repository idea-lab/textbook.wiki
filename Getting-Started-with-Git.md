# Getting Started with Git
**Git** is a wonderfully powerful tool that we'll be using in IdeaLab to collaborate with others and backup your code.
**GitHub** is git's online counterpart, allowing you to store and share code online.
I highly recommend you read [The Git Parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html) to familiarize yourself with the concepts of git, at least until you reach _Branching_.

**NOTE: If you are on a school computer, you'll be using Cloud9!**

## Setting up Cloud9
Head over to https://c9.io.

Click the GitHub icon (the Octo-Cat) in the upper right to log in with your GitHub account. Done!

## Getting Git
### Windows
GitHub has reased official git software for Windows. It can be found at:
https://windows.github.com/

### Mac OS
GitHub has reased official git software for Mac OS. It can be found at:
https://mac.github.com/

### Linux / Cloud9
Git will be pre-installed in the terminal. As as Linux / C9 user, you'll mainly be using the terminal for git.

A great resource for learning git for the terminal can be found here:
https://try.github.io/levels/1/challenges/1. You may stop when you reach _1.13 - Differences_, though you are free to learn the rest if you like.

## Creating a repository
**NOTE: Only one person should do the instructions below. Everyone else can watch along.**

Let's start by heading over to https://github.com/idea-lab.
If you're not part of the IdeaLab organization on GitHub, let a Dev know.

Click the _+New Repository_ and fill the following:

* Repository Name: your group's project name.
* Description: Keep it short and sweet.
* Public: This should be selected.
* Initialize the repository with a README: You want this to be checked.

Now, click Create Repository.

You should see that a blank repository has been created. It should now show up on the main page of the IdeaLab organization: https://github.com/idea-lab

While viewing your repository, head into _Settings_ on the right then _Collaborators_ on the left of Settings. Add all your team members below.

## Cloning the Repository
**Everyone should follow this section.**

In order to edit files in the repository, you need to **Clone the Repository**.
Cloning the repository really means: downloading the contents of a repository to a folder on your computer.

First, find the **Clone URL** of your repository. It should be listed on the right panel of your repository online.

### Windows and Mac OS
Using the git software, click the _+_ button, then select _Clone_.

Paste in the url you copied above, specify the place you want your folder to be created, and hit _Clone_!

### Cloud9
Click _Create New Workspace_, then _Clone from URL_.

Paste in the url you copied above, and hit _Create_!

## Getting the site online
**NOTE: One person should do the section below**
GitHub makes all the files in gh-pages branch available as a website online - it serves them for you!

We'll need to create the gh-pages branch first.  
In the terminal, type:  
`git checkout -b gh-pages`

Now, let's create the file called `index.html` and put something trivial inside.

It's time to get our file online. We'll need to commit and push our changes. Review the Learning Git tutorial above if you forget.  
`git add -A`  
`git commit`
`git push origin gh-pages`

## Getting changes from others
**Everyone should do this section.**
Type `git pull --rebase` to get the latest changes.
Now that the gh-pages branch has been created, you can switch to the gh-pages branch by typing `git checkout gh-pages`.

You're all set!