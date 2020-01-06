# Making a GitHub Repo after already making a project in one's computer

1. Go to the folder you created your project
2. ls-a creates a .gitignore
3. `git init`
4. `git add .`
5. `git commit -m "init new project"`
6. Should now have a [master] in command line.
7. Go to Github and make a new repo.
8. Push existing repo from the command line - take the two lines of code GitHub makes available, and paste them into the terminal


# When you accidentally push sensitive file(s) to GitHub
git rm text.txt
push.

go into commit history
* can still see what was added to the commit, such as the secrets.
* must make it so that commit never happened. Use Squashing!

## Squashing
git rebase -i HEAD~3
* goes back 3 commit from the point of the head.
* Squash uses commit, but melds into previous commit. Very commonly used. Takes a bunch of git commits and squashes them into a single commit. 

[FrontRow on Nov 11 at 3pmish](https://frontrowviews.com/Home/Event/Play/5dc9e39b4a727c4c10e7074f)

# Git Reset
Danger danger - it resets the time line by wiping it. 

# Resetting the code in your local repo to the last commit. 
```
$ git checkout . 
```
This resets all the code that is updated in the local repo - shown in `git status` as red - and resets it to the last state of code seen at the last commit. 