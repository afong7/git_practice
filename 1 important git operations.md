<!-- ## Backtracking Intros ## -->
When working on a Git project, sometimes we make changes that we want to get rid of. Git offers a few eraser-like features that allow us to undo mistakes during project creation.

EXAMPLE:
<!-- scene-5.txt -->
Hamlet: Act 1, Scene 5

Enter Ghost and Hamlet

Hamlet:
Where wilt thou lead me? speak; I'll go no further

Ghost:
Mark me.

Hamlet:
I will.

Ghost: 
My hour is almost come,
When I to sulphurous and tormenting flames
Must render up myself.

<!-- bash -->
$ git add scene-5.txt
$ git commit -m "added new lines for Ghost"
[master d8d77b7] added new lines for Ghost
 1 file changed, 6 insertions(+)

## How to see which commit you're on ##
The commit you are currently on is known as the HEAD commit. In many cases, the most recently made commit is the HEAD commit. To see the HEAD commit, enter:
$ git show HEAD
The output of this command will display everything the git log command displays for the HEAD commit, plus all the file changes that were committed.

EXAMPLE:
$ git show HEAD
commit d8d77b74e62bd1c00474368a3e6898f8088e7d9a
Author: codecademy <ccuser@codecademy.com>
Date:   Tue Jun 30 03:56:34 2026 +0000

    added new lines for Ghost

diff --git a/scene-5.txt b/scene-5.txt
index b12dd97..851c056 100644
--- a/scene-5.txt
+++ b/scene-5.txt
@@ -11,4 +11,10 @@ Mark me.
 Hamlet:
 I will.
 
+Ghost: 
+My hour is almost come,
+When I to sulphurous and tormenting flames
+Must render up myself.
+
+
:

## How to restore to the file to the last commit before your changes ##
What if you decide to change the ghost’s line in the working directory, but then decide you wanted to discard that change?
You could rewrite the line how it was originally, but what if you forgot the exact wording? The command
    $ git checkout HEAD filename
will restore the file in your working directory to look exactly as it did when you last made a commit. Filename again is the actual name of the file.

EXAMPLE:
1. After changes are made (but want to get unmade), use git diff to see the difference between scene-5.txt as it appears in the working directory vs. how it appears in your last commit
2. Use the new command to restore the file in your working directory to look as it did when you last made a commit.

$ git diff scene-5.txt
diff --git a/scene-5.txt b/scene-5.txt
index 851c056..be46d32 100644
--- a/scene-5.txt
+++ b/scene-5.txt
@@ -13,7 +13,7 @@ I will.
 
 Ghost: 
 My hour is almost come,
-When I to sulphurous and tormenting flames
+When I to sulphurous and tormenting balloons
 Must render up myself.
 

$ git checkout HEAD scene-5.txt


## How to add multiple files to the staging area ##
In Git, it’s common to change many files, add those files to the staging area, and commit them to a repository in a single commit. After you change the name in both files, you could add the changed files to the staging area with:
    $ git add filename_1 filename_2

EXAMPLE:
The code editor is open to scene-3.txt and scene-7.txt. In scene-3.txt, everywhere you see the name “LARRY” change it to “LAERTES.” 
Change all instances of “LARRY” to “LAERTES” in scene-7.txt. Then add the files to the staging area together using a single git command.
(NOTE: you can also use **git add .** if there are a lot of files)


## How to reset the changes you made to the file (aka unstage) ##
What if, before you commit, you accidentally delete an important line from scene-2.txt? Unthinkingly, you add scene-2.txt to the staging area. The file change is unrelated to the swap in the previous example and you don’t want to include it in the commit.
We can unstage that file from the staging area using:
    $ git reset HEAD filename
This command resets the file in the staging area to be the same as the HEAD commit. It does not discard file changes from the working directory, it just removes them from the staging area.
(In Git, HEAD = the current commit or the latest snapshot of the working directory)

EXAMPLE:
$ git add scene-3.txt scene-7.txt
$ git add scene-2.txt
$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        modified:   scene-2.txt
        modified:   scene-3.txt
        modified:   scene-7.txt

$ git reset HEAD scene-2.txt
Unstaged changes after reset:
M       scene-2.txt

## How to reset changes if you don't know which commit it went wrong ##
What if you don't know where you went wrong? Git enables you to rewind to the part before you made the wrong turn. You can do this with:
    $ git reset commit_SHA
where commit_SHA = the first 7 characters of the SHA of a previous commit. For example, if the SHA of the previous commit is 5d692065cf51a2f50ea8e7b19b5a7ae512f633ba, use: $ git reset 5d69206.
HEAD is now set to that previous commit.


## REVIEW ##
Before reset:
- HEAD is at the most recent commit
After resetting:
- HEAD goes to a previously made commit of your choice
- The gray commits are no longer part of your project
- You have in essence rewound the project’s history

Commands:
- git checkout HEAD filename: Discards changes in the working directory.
- git reset HEAD filename: Unstages file changes in the staging area.
- git reset commit_SHA: Resets to a previous commit in your commit history.
- git add filename_1 filename_2: Adds multiple files to the staging area with a single command.
    - If you know you want to add every file in the working directory to the staging area, instead of adding each file individually, you can use a shortcut: git add .


# PROJECT 1 #
Checkout the HEAD version of road-not-taken.txt to discard changes made to the working directory.
Close and re-open the file to see the result.
    $ git checkout HEAD road-not-taken.txt
    $ git reset HEAD road-not-taken.txt
    Unstaged changes after reset:
    M       oven-bird.txt

Take a look at oven-bird.txt to see if it has also been tampered with. Indeed it has! We’ll want to discard changes in the working directory again. 
Use the shortcut 
    $ git checkout -- filename 
which does the same exact thing that git checkout HEAD filename does
    $ git checkout -- oven-bird.txt
    $ git reset HEAD oven-bird.txt
    Unstaged changes after reset:
    M       road-not-taken.txt

You had to change the files drastically. Add all three files to the staging area and make a commit
    $ git add road-not-taken.txt oven-bird.txt fire-and-ice.txt
    $ git commit -m "drastic changes to all 3 poems"
    [master ae43521] drastic changes to all 3 poems
    3 files changed, 12 insertions(+)

A little later you take a look at the current state of your poems and regret your last commit. Reset your Git project to the commit before you made those drastic changes.
    $ git log
    commit ae435214234035feb215e61a67f1e7c7013cfef2
    Author: codecademy <ccuser@codecademy.com>
    Date:   Tue Jun 30 07:36:12 2026 +0000

        drastic changes to all 3 poems

    commit 7ea63e5dc22abcc745f50ebe656356916455e59e
    Author: codecademy <ccuser@codecademy.com>
    Date:   Tue Jun 30 07:34:10 2026 +0000

        Modified road not taken and oven bird

    commit 8a8cf5a34991e23726fab0d5cfa630b6fb069dd6
    Author: danasselin <johndoe@example.com>
    Date:   Thu Nov 19 11:05:57 2015 -0500

        Start Fire and Ice

    commit 7a737817881418fd12225ea3bd415c5ee9214eb8
    Author: danasselin <johndoe@example.com>
    $ 
    $ git reset 7ea63e5
    Unstaged changes after reset:
    M       fire-and-ice.txt
    M       oven-bird.txt
    M       road-not-taken.txt


# PROJECT: ASCII Portfolio #
The ASCII face in portrait.txt had a goatee in the last commit, but it was deleted in the working directory. Taking a second look, you want the goatee back.
Discard changes in the working directory for portrait.txt.
    $ git checkout -- portrait.txt
Close and reopen portrait.txt to see the result.

It looks like every file has its date written incorrectly.
Change the completion dates on every file, clicking Save after each change.
Next, add all your changes to the staging area with a single command and make a commit.
    $ git add portrait.txt house.txt tree.txt
    $ git commit -m "modified completion dates"
    [master 6a6b252] modified completion dates
    3 files changed, 19 insertions(+), 2 deletions(-)
    create mode 100644 house.txt
<!-- (instead of adding each file individually, you can use a shortcut: git add .) -->

It turns out that house.txt is an experiment and doesn’t belong in the commit you’re staging. Reset the staging area to remove house.txt then make a commit.
    $ git reset HEAD house.txt
    Unstaged changes after reset:
    M       house.txt
    $ git commit -m "added artist name"
    [master 8201215] added artist name
    2 files changed, 4 insertions(+), 1 deletion(-)


# HANDY OPERATIONS #
https://www.codecademy.com/courses/learn-git/articles/handy-git-operations











