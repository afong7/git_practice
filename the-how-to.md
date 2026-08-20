## Setting up a project with GitHub ##
You have a project on your computer
1. Go to the project folder: 
cd /path/to/MY_PROJECT

2. Check whether Git is already initialized:
git status
a. If you get: "fatal: not a git repository"
initialize Git:
git init
b. Then:
git branch -M main

3. Add your GitHub repository:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

4. Making your commit
a. Once your project is ready:
git status
b. Then:
git add . (or git add filename)
c. Check again:
git status
You'll see something like:
    Changes to be committed:
        modified: index.html
        modified: style.css
        new file: script.js
d. Then commit:
git commit -m "Initial commit"

5. Pushing to GitHub
The standard command is:
git push -u origin main

After you've successfully pushed once, you can usually just use:
git push
because Git knows that your local main tracks origin/main.

<!-- GitHub documents the basic syntax as:
git push REMOTE-NAME BRANCH-NAME
with origin main being the common case -->

------------------------------------------------------------------------------------------------
## Two-computer workflow ##
The project exists on GitHub but NOT on second computer
1. Clone it:
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
2. Then:
cd YOUR_REPOSITORY

# Basic workflow #
When you sit down at either computer
a. git status
b. git pull
c. Then work.

d. When you're done:
git status
git add .
git commit -m "Describe what I changed"
git push

e. Then when you switch computers:
git pull

--------------------------------------------------------------------------------
# In more detail... #

Starting work on Computer A
1. Before doing anything:
git status

2. Then:
git pull
This gets the newest version from GitHub. Then edit normally.

3. When you're finished:
git status
git add .
git commit -m "Describe my changes"
git push


Switching to Computer B
1. Go to the project directory.
If you already cloned it:
cd MY_PROJECT

2. Then:
git pull
Now Computer B has the commits you pushed from Computer A.

3. Work on your code.

4. Then:
git add .
git commit -m "Describe changes"
git push


# HOWEVER #
If the project already exists on Computer B
This is important.
Suppose you already have:
MY_PROJECT/
on Computer B.
And you also have:
MY_PROJECT/
on GitHub.
Don't immediately run git init and start merging random histories.
If the local folder is just an old copy and you don't need any changes inside it, the cleanest solution is often:
1. Back up anything important.
2. Delete/rename the old local folder.
3. Clone the GitHub repository.
git clone https://github.com/YOUR_USERNAME/MY_PROJECT.git

------------------------------------------------------------------------------------------------
## What git status actually tells you ##
git status

You might see:
1. Everything is good
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

🎉 You're synced.


2. You changed files but haven't committed
Changes not staged for commit:
    modified: index.html

You need:
git add .
git commit -m "Update index"


3. You staged files
Changes to be committed:
    modified: index.html

You need:
git commit -m "Update index"


4. Your local computer has commits GitHub doesn't
Something like:
Your branch is ahead of 'origin/main' by 2 commits.

You need:
git push


5. GitHub has commits your computer doesn't
Something like:
Your branch is behind 'origin/main' by 2 commits.

You need:
git pull


6. Both have different commits
Something like:
Your branch and 'origin/main' have diverged,
and have 2 and 1 different commits each.

This is what happened to you earlier.
You need to integrate the two histories rather than simply pushing.

------------------------------------------------------------------------------------------------
## FETCH vs. PULL ##
Use pull when you simply want the newest version.
Use fetch when you want to inspect what's changed before integrating it.

------------------------------------------------------------------------------------------------
## COMMON ERRORS ##

1. fatal: not a git repository
You're probably in the wrong folder.

a. Run:
pwd
and:
ls

b. Navigate into your project:
cd YOUR_PROJECT

c. Then:
git status

d. If the folder isn't a Git repository yet:
git init

e. continue next steps


2. remote origin already exists
error: remote origin already exists

a. Check it:
git remote -v

b. If it's pointing to the wrong repository:
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

c. Then verify:
git remote -v


3. src refspec main does not match any
You might run:
git push origin main
and get:
error: src refspec main does not match any
Usually this means you haven't made a commit yet.

a. Check:
git status

b. Then:
git add .
git commit -m "Initial commit"
git push -u origin main


4. non-fast-forward
! [rejected] main -> main (non-fast-forward)
It means GitHub has commits that your local branch doesn't have. Git refuses to push because doing so could overwrite remote history. GitHub Docs

a. Usually:
git pull

b. Then:
git push

c. If Git says the branches have diverged and asks you to choose a strategy, you can explicitly merge:
git pull --no-rebase
or rebase:
git pull --rebase


5. Your branch and origin/main have diverged
Example:
Your branch and 'origin/main' have diverged,
and have 2 and 1 different commits each.
This means:
       local commits
           ↓
A ── B ── C
 \
  D ── E
      ↑
   GitHub
Both sides have work.
You need to combine them.

a. First:
git fetch origin

b. Then:
git merge origin/main
Or:
git pull --no-rebase


6. Merge conflict
You might see:
CONFLICT (content): Merge conflict in index.html
This means Git doesn't know which version to keep.
Open the file.
You'll see something like:
<<<<<<< HEAD

your local code

=======

GitHub's code

>>>>>>> origin/main
You manually decide what the final code should be.

a. Remove the:
<<<<<<<
=======
>>>>>>>
markers.

b. Then:
git add .

c. Then:
git commit

d. Then:
git push
If you realize you don't want to deal with the conflict
If you're in a merge:
git merge --abort


7. Git opens an editor asking for a merge commit message
You see:
Merge remote-tracking branch 'origin/main'

# Please enter a commit message...
Git is asking:
"What should I call this merge commit?"

Usually you can accept the default.
a. If you're in Vim:
Esc
:wq
Enter

b. After that, run:
git status

c. If it says something like:
On branch main
nothing to commit, working tree clean
then run:
git push -u origin main


8. fatal: couldn't find remote ref main
This means Git asked GitHub for a branch called main, but the remote didn't have that branch.

a. Check:
git branch -r
and:
git remote -v
Also:
git ls-remote --heads origin

b. If the remote branch is actually master:
git pull origin master

c. If the repository is supposed to use main, you may need to create/push it:
git push -u origin main


9. upstream is gone
You might see:
Your branch is based on 'origin/main',
but the upstream is gone.
This means your local branch is configured to track a remote branch that no longer exists.

a. You can remove the tracking relationship:
git branch --unset-upstream

b. Then establish it again after pushing:
git push -u origin main


10. Updates were rejected because the tip of your current branch is behind
Same basic situation as non-fast-forward.

a. Do:
git pull

b. Then resolve any conflicts.

c. Then:
git push


11. "Please tell me who you are"
You might get:
Author identity unknown

a. Configure your Git identity:
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

b. Check:
git config --global --list


12. Large files
You might get errors related to large files.
If you have something like:
game_video.mp4
that's hundreds of MB, consider whether it should actually live in the repository.

a. For large files, Git LFS is an option:
git lfs install

b. then:
git lfs track "*.mp4"

c. Then:
git add .gitattributes
git add .
git commit -m "Track video files with Git LFS"
git push

------------------------------------------------------------------------------------------------
## Diagnostic tools ##
1. Before doing anything complicated:
git status

2. If you're unsure what's happening:
git log --oneline --graph --all --decorate -10
- This is one of the commands we've been using today, and it's extremely useful because it lets you visually see:
* local commit
* local commit
|\
| * remote commit
|/
* shared commit

3. Also:
git remote -v
- answers "Which GitHub repository is this folder connected to?"
And:
git branch -vv
- answers: "Which remote branch is my current branch tracking?"

Those four commands are your diagnostic toolkit:
git status
git remote -v
git branch -vv
git log --oneline --graph --all --decorate -10

------------------------------------------------------------------------------------------------
## THE WHAT DO I DO DECISION TREE ##
1. I just started working
git pull

2. I changed files
git status
git add .
git commit -m "What I changed"
git push

if git push says "Everything up-to-date"
You're done. ✅

if git push says "non-fast-forward"
git pull
Then:
git push
if Git reports a conflict, stop and resolve it.

3. git pull says branches have diverged
Run:
git status
git fetch origin
git log --oneline --graph --all --decorate -10

Then decide whether to merge or rebase. For your current level, merge is the safer conceptually simple option.

4. Git says "CONFLICT"
Open the conflicted files, resolve the <<<<<<<, =======, >>>>>>> sections, then:
git add .
git commit
git push

Or abort:
git merge --abort

5. GitHub says "secret detected"
Stop. Don't bypass it.
Find the secret, revoke/rotate it if real, remove it from Git history, and add the relevant file/pattern to .gitignore.

6. Git says "not a git repository"
You're probably in the wrong folder:
pwd
ls
cd YOUR_PROJECT

7. You're on a new computer
If the project exists on GitHub:
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
Then:
cd YOUR_REPOSITORY
git pull