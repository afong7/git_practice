<!-- ## hello git! ## -->
Git is a software that allows you to keep track of changes made to a project over time. Git works by recording the changes you make to a project, storing those changes, then allowing you to reference them as needed. We’ll learn Git by using it to help us write a screenplay called Harry Programmer and the Sorcerer’s Code.

We’ll get started by taking a look at the screenplay project.


## PROJECT: Harry Programmer and the Sorcerer’s Code: Scene 1 ##
Now that we have started working on the screenplay, let’s turn the sorcerers-code directory into a Git project. We do this with: 
$ git init 
The word init = initialize. The command sets up all the tools Git needs to begin tracking changes made to the project.
EXAMPLE:
$ git init
Initialized empty Git repository in /home/ccuser/workspace/sorcerers-code/.git/

## git workflow ##
A Git project can be thought of as having three parts:
1. A Working Directory: where you’ll be doing all the work: creating, editing, deleting and organizing files
2. A Staging Area: where you’ll list changes you make to the working directory
3. A Repository: where Git permanently stores those changes as different versions of the project

## How to check the status of changes to your file ##
As you write the screenplay, you will be changing the contents of the working directory. You can check the 
status of those changes with: git status 
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        scene-1.txt

nothing added to commit but untracked files present (use "git add" to track)
(Untracked files: Git sees the file but has not started tracking changes yet.)

## How to add a file to the staging area ##
In order for Git to start tracking scene-1.txt, the file needs to be added to the staging area.
We can add a file to the staging area with: git add filename
where filename refers to the name of the file you are editing
EXAMPLE:
$ git add scene-1.txt
$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   scene-1.txt

## How to see what changes were made to the file ##
Since the file is tracked, we can check the differences between the working directory and the staging area with:
$ git diff filename
EXAMPLE:
code (scene-1.txt): 
Harry Programmer and the Sorcerer’s Code: Scene 1
Dumblediff: I should've known you would be here, Professor McGonagit.

bash:
$ git diff scene-1.txt
diff --git a/scene-1.txt b/scene-1.txt
index c33ce4c..d14d170 100644
--- a/scene-1.txt
+++ b/scene-1.txt
@@ -1 +1,2 @@
 Harry Programmer and the Sorcerer’s Code: Scene 1
+Dumblediff: I should've known you would be here, Professor McGonagit.
$ git add scene-1.txt
$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   scene-1.txt

Notice the output: “Harry Programmer and the Sorcerer’s Code: Scene 1” is in the staging area, as indicated in white.
Changes to the file are marked with a + and are indicated in green.

## How to commit your changes in a file to the repo ##
A commit permanently stores changes from the staging area inside the repository.
One more bit of code is needed for a commit: the option -m followed by a message. Here’s an example: git commit -m "Complete first line of dialogue"
Standard Conventions for Commit Messages:
1. Must be in quotation marks
2. Written in the present tense
3. Should be brief (50 characters or less) when using -m

EXAMPLE:
git commit -m "Added the first line of dialogue"
[master (root-commit) 5aeb260] Added the first line of dialogue
 1 file changed, 2 insertions(+)
 create mode 100644 scene-1.txt

## How to see the log of commit history ##
Commits are stored chronologically in the repository and can be viewed with: git log

EXAMPLE:
$ git commit -m "Added the first line of dialogue"
[master (root-commit) 5aeb260] Added the first line of dialogue
 1 file changed, 2 insertions(+)
 create mode 100644 scene-1.txt
$ git log
commit 5aeb2601054f294a285afeedb1e72760535dd806
Author: codecademy <ccuser@codecademy.com>
Date:   Tue Jun 30 03:34:21 2026 +0000

    Added the first line of dialogue

In the output, notice:
1. A 40-character code, called a SHA, that uniquely identifies the commit. This appears in orange text.
2. The commit author (you!)
3. The date and time of the commit
4. The commit message

Note: If your cursor gets stuck in “git log” mode in the terminal, press q on your keyboard to escape.


## REVIEW ##
Use Git commands to help keep track of changes made to a project:
- git init creates a new Git repository
- git status inspects the contents of the working directory and staging area
- git add adds files from the working directory to the staging area
- git diff shows the difference between the working directory and the staging area
- git commit permanently stores file changes from the staging area in the repository
- git log shows a list of all previous commits

EXAMPLE:
$ git init
Initialized empty Git repository in /home/ccuser/workspace/snapfit-robots/.git/
$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        disclaimer.txt
        instructions.txt
        warranty.txt

nothing added to commit but untracked files present (use "git add" to track)
$ git add disclaimer.txt
$ git add instructions.txt
$ git add warranty.txt
$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   disclaimer.txt
        new file:   instructions.txt
        new file:   warranty.txt

$ git commit -m "added 3 new files to project"
[master (root-commit) da80bea] added 3 new files to project
 3 files changed, 70 insertions(+)
 create mode 100644 disclaimer.txt
 create mode 100644 instructions.txt
 create mode 100644 warranty.txt
$ git log
commit da80bea4ebb8de6c03c6cb24ffe145bc5b25ccf1
Author: codecademy <ccuser@codecademy.com>
Date:   Tue Jun 30 03:49:56 2026 +0000

    added 3 new files to project
$ git add disclaimer.txt
$ git commit -m "added warning to disclaimer.txt"[master c601623] added warning to disclaimer.txt
 1 file changed, 1 insertion(+)
$ git log
commit c6016232a45cfaca2e03b830b96fa74d6c54c570
Author: codecademy <ccuser@codecademy.com>
Date:   Tue Jun 30 03:50:43 2026 +0000

    added warning to disclaimer.txt

commit da80bea4ebb8de6c03c6cb24ffe145bc5b25ccf1
Author: codecademy <ccuser@codecademy.com>
Date:   Tue Jun 30 03:49:56 2026 +0000

    added 3 new files to project
