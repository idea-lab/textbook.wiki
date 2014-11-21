# Configuring a Website with GitHub
_Prerequisite: [[Getting Started with GitHub And C9]]_

So, you've set up your repository in C9, shared the C9 url with your team, and your team has gotten the site to display something. Now it's time to give the site a more permanent home than the mile-long C9 preview URL.

Every repository stored on GitHub has the capability to host a webpage. The contents of the webpage should go into the `gh-pages` branch.

**What are branches?** You can think of them as multiple folders, each containing different versions of your entire project. (I know I'm lying, but it's for your own good).

**One person per team should perform the instructions below.**

By default, GitHub starts everyone off a branch called `master`. We'll rename it to `gh-pages` with a little dash of git in the C9 terminal.

`git branch -m gh-pages`

We've only renamed the branch on C9. Let's update our repository on GitHub with our newly renamed branch.

`git push origin gh-pages`

Great. GitHub still thinks that the `master` branch still exists, so let's change that.

Head over to your repository on GitHub and into Settings on the right.
Where it says _Default branch:_ `master`, change it to `gh-pages`.

Unfortunately, you currently can't delete GitHub's master branch from the GitHub web interface, so we'll return to the terminal in C9 for the cleanup. Time to kiss that `master` goodbye.

`git push origin --delete master`

And one last thing: C9 creates a hidden folder called .c9 that you don't want in your site. So, you should tell git to ignore it.

1. Create a file in your C9 workspace called `.gitignore`, all lower case. If it already exists, open it.
2. Add `.c9` on its own line somewhere in the file
3. Update your site (when you're ready)

All right! Everything is set up and ready for you to upload your code, which will be automagically hosted at `http://idea-lab.github.io/your-repository-name-here`.

**The above should be done ONLY ONCE FOR YOUR REPOSITORY.**
## Updating your site
Now that your site is setup, or whenever you're ready to publish your team's recent changes to your site, here's how you do it:

First, commit your changes.

`git add -A .` tells git to include all files in the commit.

`git commit` actually commits your files. Type in the commit message in the editor, press Ctrl+X to save, and type Y to confirm the save.

Then, push your commit to GitHub.

`git push origin gh-pages`

That's it! Your online site will update almost instantly. Except if it's your first time, then it might take up to 10 minutes.