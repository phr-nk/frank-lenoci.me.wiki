
If you want to add a new feature...

1. Create a local branch
git checkout master
git pull
git checkout -b <branch-to-create>

I would recommend you open an issue (from the UI tab above) and name your branch using this convention: initials-issue-number, e.g. ck-issue-1. That way, it will always be unique and we can determine why the branch exists by checking out the issue opened.
2. Complete your feature locally on this branch
Don't break the codebase 😉.

Keep it small, something you can do in 1-3 days, so it doesn't lag behind the master.

Now that you've completed your feature...

3. Push your local branch to the origin
git checkout master
git pull
git checkout <branch-you-created>
Use this if your local master was not up-to-date: git merge master

If running git pull in the local master fetched new code from the remote master, there may be conflicts. It's better to resolve them locally than on GitHub. Once you've successfully merged (if necessary), upload your code to our remote GitHub repo.

git push --set-upstream origin <branch-you-created>

Now your branch appears to all of us on GitHub. It's time to...
4. Make a pull request to merge that branch into master
At this point, you should make a pull request which tells everyone on the project: "review the code in my branch, so it can be merged into master." You can access this from a UI tab above.

We're able to deny the request if your changes break the functionality of the web app (which is why this is a better practice than just pushing everything straight into master).

Once the changes have been incorporated into master, you should just delete your local branch (don't re-use it):

git branch -d <branch-you-created>

Start the process over again if you have a new feature you want to implement.
