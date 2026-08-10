# 📘 Phonetic Website — Comparative Study: Git vs. Jujutsu (`jj`)

> *"To understand the present of version control, we must respect those who shaped its foundations and recognize those who are designing its future."*

---

### 🏛️ Origins and Philosophy

* **Git (Linus Torvalds, 2005):** Designed by the creator of Linux to replace BitKeeper, Git revolutionized software development with its distributed architecture, speed, and integrity through DAG (*Directed Acyclic Graph*) hashes. However, its interface and mental model have accumulated complexities that often create friction around the Staging Area and state management.

* **Jujutsu (Martin von Zweigbergk, 2021+):** Developed by Martin von Zweigbergk (a version-control tools specialist with a notable history of working on Git and Mercurial at Google), **Jujutsu (`jj`)** emerged as a modern version control system compatible with Git's tree. It reimagines the workflow while keeping Git's engine under the hood, eliminating staging-area friction, introducing automatic drafts, undoable operations (`jj undo`), and treating conflicts as first-class data.

This repository follows and adapts the exercises from **Roberto Vormittag's** book, translating the traditional Git workflow into the elegant and fluid mental model of Jujutsu.



#📜 Preamble: From Git's Absolute Reign to Jujutsu's Youthful Boldness
#### 👑 The Sovereign King: More Than Two Decades of Git
For more than twenty years, Git has reigned supreme and virtually uncontested in software development. Created to meet the need for a fast, robust distributed version control system, it became the backbone of virtually every modern project—from a simple web page on a student's whiteboard to large-scale enterprise development integrated with platforms such as GitHub. It shaped the way we think about branches, commits, and collaboration. However, the weight of the years also brings original design decisions that, although brilliant for their time, now impose unnecessary mental friction (such as the famous and intimidating staging area for beginners).

#### 🥋 The Young Revolutionary: Jujutsu's "Non-History"
By contrast, Jujutsu (jj) emerges almost like a bold teenager: still experimental, exploring new paths and taking its first steps toward maturity, yet carrying an energy capable of producing seismic changes in the way we think about version control. jj does not merely try to be another interface for Git; it proposes rethinking the tool's mental model. By eliminating the need to think in terms of transition areas and focusing entirely on a dynamic graph of revisions (Parent and Working Copy), it points toward the future with remarkable lightness.

## 🎨 Mental Model: The Visual Architecture of Git vs. Jujutsu

To understand the practical benefits of Jujutsu, we need to contrast how each tool handles your code.

### 1. The Traditional Git Workflow: Three Areas of Friction

In classic Git (as presented in Roberto Vormittag's teaching approach), the developer must move code through three distinct stages before it is saved in the history:

```mermaid
graph LR
    WD["📁 Working Directory<br/><i>(Files on Disk)</i>"]
    SA["⏳ Staging Area / Index<br/><i>(Waiting Room)</i>"]
    REPO["📦 Repository / HEAD<br/><i>(Recorded History)</i>"]

    WD -- "git add" --> SA
    SA -- "git commit" --> REPO
    SA -. "git restore --staged" .-> WD
    REPO -. "git reset" .-> SA

    style WD fill:#2d3748,stroke:#cbd5e0,color:#fff
    style SA fill:#d69e2e,stroke:#cbd5e0,color:#fff
    style REPO fill:#2b6cb0,stroke:#cbd5e0,color:#fff

```
The Friction in Git: If you modify a file and forget to run `git add`, your changes remain "loose" and do not enter the commit. Beginners must manually manage what goes into and out of the Staging Area.

### 2. The Jujutsu (jj) Model: The Living Graph
In Jujutsu, there is no Staging Area. Your Working Copy is always an active revision of the history itself:
```mermaid
graph TD
    OLD["📜 Previous Commit / History<br/>(Consolidated revision)"]
    PARENT["📌 Parent Revision (@-)<br/>Stable base commit"]
    WORK["✏️ Working Copy Revision (@)<br/>Your local disk now (Live draft)"]

    OLD --> PARENT
    PARENT --> WORK

    classDef past fill:#1a202c,stroke:#4a5568,color:#a0aec0
    classDef parent fill:#2b6cb0,stroke:#63b3ed,color:#fff
    classDef working fill:#6b46c1,stroke:#b794f4,color:#fff

    class OLD past
    class PARENT parent
    class WORK working
```

### 3. Peaceful Coexistence: The --colocate Mode
When using `jj git init --colocate`, both structures work together under the same directory. jj manages the draft while keeping the `.git` directory 100% up to date for GitHub and other tools:

```mermaid
graph TD
    subgraph Projeto ["📂 phonetic-website-jj"]
        GIT["⚙️ .git/<br/><i>Traditional Git Backend</i>"]
        JJ["🥋 .jj/<br/><i>Jujutsu Engine</i>"]
        FILES["📄 Project Files<br/><i>(index.html, style.css)</i>"]
    end

    FILES <-->|"Continuous Tracking"| JJ
    JJ <-->|"Automatic Synchronization"| GIT
    GIT <-->|"Remote Push / Pull"| GITHUB["🐙 GitHub Remote"]

    style GIT fill:#c53030,stroke:#cbd5e0,color:#fff
    style JJ fill:#805ad5,stroke:#cbd5e0,color:#fff
    style FILES fill:#2d3748,stroke:#cbd5e0,color:#fff
    style GITHUB fill:#1a202c,stroke:#cbd5e0,color:#fff
```

### Creating the website that will support us throughout the demonstration process:

### 🛠️ Step by Step: Initializing the Repository and the Visual Prompt

With the concept in mind, we execute the PowerShell commands to create the `phonetic-website-jj` project environment.

### 1. The Terminal Command Sequence

```powershell
# 1. Create the project folder
mkdir phonetic-website-jj

# 2. Enter the newly created directory
cd phonetic-website-jj

# 3. Initialize the repository in hybrid mode (JJ + Git)
jj git init --colocate

```
> $|$
Initialize the repository in colocated mode:
This command creates both the Jujutsu (`.jj`) and Git (`.git`) structures simultaneously.

### 4. Link the local repository to GitHub
git remote add origin [https://github.com/linduarte/phonetic-website-jj.git](https://github.com/linduarte/phonetic-website-jj.git)

![](_assets/image-20260805-153841-0d4xnt.png)

### 🔍 Terminal Anatomy: What happened in the screenshot?

By analyzing the execution step by step, we can observe the exact moment when the combination of **Starship** (our visual prompt renderer) and **Jujutsu** comes into action:

1. **`mkdir` and `cd` (Creation and Navigation):**
   Before initialization, the prompt displays only the directory path (`D:\reposground\personal\phonetic-website-jj`). The terminal does not yet recognize an active repository.

2. **`jj git init --colocate` (Hybrid Initialization):**
   Jujutsu responds by confirming `Initialized repo in "."`. From this millisecond onward, two structures are created simultaneously in the folder:
   * The `.jj/` directory (for the modern Jujutsu engine).
   * The `.git/` directory (because of the `--colocate` flag, ensuring full compatibility with tools in the Git ecosystem).

3. **Prompt Transformation (Starship's Visual Reading):**
   As soon as the repository is created, **Starship** (a prompt utility configured in PowerShell to read system state) detects the presence of `.jj` and automatically changes the terminal interface:
   ```text
   ..._phonetic-website-jj 🥋 vrrz 🕒15:07 >

🥋 (Jujutsu Kimono): The martial-arts symbol that Starship uses to visually indicate that you are inside a repository managed by Jujutsu.

vrrz (Active Worker Change ID @): This is the unique and stable identifier of your Working Copy Revision (@). In jj, each active draft receives a short letter code (such as vrrz) so you always know exactly which "blank page" in the history you are standing on.

git remote add origin ... (GitHub Connection):
Because the repository operates in colocated mode, the native Git command works perfectly for linking the project to GitHub, demonstrating the harmonious coexistence of the two tools.

💡 Note: If you want to configure Starship in PowerShell to provide this same real-time visual representation of Jujutsu, see Appendix A at the end of this guide.

And in Appendix A at the end of the document, the `starship.toml` section is consolidated as follows:

```TOML, INI
[jj]
symbol = "🥋 "
format = "on [$symbol$change_id]($style) [($description)]($style) [$working_copy]($style) "
style = "bold purple"
```

📝 Ground Zero: Comparing `jj status` vs. `git status`
Before adding any project files, we run both commands to observe how each tool sees the "empty folder":

```Powershell
jj status
git status
```
![](_assets/image-20260805-160721-q6qf17.png)

🔍 What does the screenshot reveal?
1. The Jujutsu View (`jj status`):
The working copy has no changes.: Confirms that the directory is clean.

Working copy (@) : vrrznuln b2993dd8 (empty) (no description set):

@: Indicates your active Working Copy Revision.

vrrznuln: The unique Change ID (the stable identity of this change).

b2993dd8: The backend Commit ID.

(empty): Confirms that this draft commit does not yet contain modified files.

Parent commit (@-) : zzzzzzzz 00000000 (empty) (no description set):

Shows that the parent (@-) of your draft is the null root (`root()`).

2. The Git View (`git status`):
On branch main: Git focuses on the active branch.

No commits yet: Indicates that the repository is at the starting point.

nothing to commit (create/copy files and use "git add" to track):

Here is Git's classic language: it explicitly tells you that you will need to use `git add` as soon as you create files.


### 💡 Why is this comparison revealing?
In Git, a repository with no commits is "empty." In Jujutsu, even without files, you already have an active Working Copy (@) with an identifier (vrrznuln) ready to receive edits. The "workspace" exists even before the first file is created!

![](_assets/image-20260805-162320-06l52p.png)


📝 The Golden Moment: Adding the "Phonetic Website" Files
After copying the website files into the folder, we run `jj status` and `git status` again. The contrast speaks for itself:

1. The Jujutsu Reaction (`jj status`):
A README.md, A cities.html, etc.: The green A (Added) prefix confirms that jj has already automatically absorbed all files into the active revision @.

Zero additional commands: You did not need to type `git add .` or select files. The @ draft is live and ready.

2. The Git Reaction (`git status`):
Changes not staged for commit: Git puts the files into a "limbo" ("not staged").

no changes added to commit (use "git add"...): It explicitly requires a manual user action before anything can be recorded.

🎯 The Diagnosis for the Guide
This screenshot visually demonstrates the end of Staging Area friction: while Git requires beginners to understand the concept of "preparing files," Jujutsu simply understands that if the files are on disk, they belong to the current working revision.

In Vormittag's book, this chapter is devoted entirely to teaching the reader to select files and move them to the index via `git add`. In our Jujutsu (jj) guide, we turn this step into a major didactic revelation: the step that does not need to be performed!


## 🛑 Step 4: Adding files to the index (staging area) — Or the Ghost Step

In Chapter 3 of Roberto Vormittag's book, **Step 4** is the moment when the reader learns to use the command:

```bash
git add .
# ou
git add index.html
```
In traditional Git, the purpose is to "prepare" files (staging) before consolidating the commit.

👻 Why is this step a "Ghost" in Jujutsu?
As we saw in the terminal screenshot in the previous step, Jujutsu eliminates the staging-area concept.

When the Phonetic Website files were placed in the folder, jj immediately included them in the active working node (@).

In Git: Work on disk ➔ (requires git add) ➔ Staging Area ➔ (requires git commit) ➔ History

In Jujutsu: Work on disk = Working Copy Revision (@) (Already in history as a live draft!)

💡 What if I wanted to commit only SOME files?
A crucial question a beginner may ask is: "If jj tracks everything automatically, how do I separate changes into different commits (the equivalent of a selective `git add`)?

In jj, you do not choose what to "add"; you choose how to split your draft!

If you want to move only part of the files into a previous or new commit, Jujutsu provides the `jj split` command:

```Powershell
# Divide the current draft (@), allowing you to choose which files go into the parent revision
jj split
```
jj opens an interactive interface for you to choose which files remain in the previous revision and which continue in the draft. There is no need to manage the index.

![](_assets/image-20260805-163927-7nvghg.png)

This Jujutsu TUI (Terminal User Interface) screen is one of the tool's most elegant features. It appears precisely when you want to answer the question: "I want to split the changes in my draft into two separate commits."

📝 What are we seeing on the screen?
The `jj split` interface displays a list of all files modified in your active draft:

 [ ] (Unchecked boxes): Files that will remain in the first commit (the revision left behind).

 [X] (Checked / selected boxes): Files that will go into the second commit (the new draft).

README.md (Highlighted): The cursor is positioned on the README.md file.

(+) on the right: Indicates that the file was newly created/added.

🛠️ How to interact with this screen:
Space (Space): Toggles between checking [X] and unchecking [ ] the selected file.

Up / Down Arrow: Navigates through the file list.

c or Ctrl+C / Enter (according to the menu instruction): Confirms the split.

```Plaintext
Quit
You have changes to 1 file. Are you sure you want to quit?
```
📝 What does the screenshot show us?
File Selection: You selected README.md (the marker changed from ( ) to (•)).

Error Protection: When you try to exit before completing the operation, jj displays this safety warning that there are pending changes in 1 file, preventing you from accidentally canceling the process.

🛠️ How to proceed in the terminal now:
If you want to CANCEL the split (keeping all files together in the same initial commit):

![](_assets/image-20260805-165442-gwb54e.png)

Select [Quit] with the arrows and press Enter (or press Esc).

If you want to CONFIRM the split (putting the .html and .css files in the first commit and README.md in the second commit):

Select [Go Back], press Enter, and then select the option to confirm the split in the top menu (c or Ctrl+C, depending on the key shown in the footer).

Once you close the TUI screen, we can run `jj describe` on the draft and prepare to push the code to GitHub.

[Go Back] [Quit]

After selecting [Quit] and closing the TUI, Jujutsu simply reported:

```Plaintext
Error: Failed to edit diff
Caused by:
1: Failed to record changes
2: cancelled by user
```

This assures the reader of the guide that canceling an operation is 100% safe: nothing was changed, no file was lost, and your @ draft remains intact with all Phonetic Website files together!

🛡️ **Jujutsu Safety:** If you open `jj split` and decide to cancel (by leaving the TUI), `jj` stops the process without changing anything (`cancelled by user`). All your files remain intact in the current revision.

### 🚀 5. Publishing to GitHub: Bookmark and Push

In Jujutsu, Git "branches" are called **Bookmarks**. To send our change to the remote GitHub repository, we associate a *bookmark* with our revision and push it:

```powershell
# 1. Define the intent of the current revision
jj describe -m "feat: adiciona estrutura inicial do Phonetic Website"

# 2. Create the 'main' bookmark pointing to the working copy (@)
jj bookmark create main -r "@"

# 3. Push the bookmark to the remote repository (GitHub)
jj git push -b main
```

![](_assets/image-20260808-191428-gfssr6.png)

![](_assets/image-20260808-191504-io21m6.png)

![](_assets/image-20260808-192413-kxgepz.png)

🔍 Anatomy of the Terminal Output

```Plaintext
Updated signatures of 1 commits.
Changes to push to origin:
  bookmark: main [add to 5ed013711bbf]
git: Writing objects: 100% (11/11)... done.
Warning: The working-copy commit became immutable; a new commit has been created on top of it.
Working copy (@) now at: yttrqkpk db304b0d (empty) (no description set)
Parent commit (@-)   : vrrznuln 5ed01371 main | feat: adiciona estrutura inicial do Phonetic Website
```

🎯 What just happened here?
Updated signatures of 1 commits: If SSH commit signing is enabled in your environment, jj automatically signs the revision before transmitting it to GitHub.

The working-copy commit became immutable: A fundamental Jujutsu concept! As soon as a commit is sent to the remote server, jj marks it as immutable. This prevents you from accidentally rewriting history that has already become public.

The New Blank Page (yttrqkpk): Instead of leaving you stuck on the change that was just pushed, Jujutsu freezes revision vrrz on main and instantly opens a new clean draft (yttr) at the top of the tree, ready for your next steps.

### 🛠️ 6.0 Implementing a Feature Request: Adding the Letter "D"

A *feature request* is a request to change or add new functionality to an application. In this exercise, we received the requirement to include the letter **D** throughout the **Phonetic Website**.

For this, we edit the three HTML files in the working directory:
* **`cities.html`**: add the city **Detroit**
* **`names.html`**: add the name **David**
* **`pilots.html`**: add the aviation phonetic term **Delta**

## 💾 6.1 Saving the New Version to the Local Repository

As presented by Vormittag, after making the changes (adding the letter "D" to `cities.html`, `names.html`, and `pilots.html`), the next step is to store these changes as a new version of the website in the local repository.

---

### 🔄 The Difference Between the Two Models

#### The Git Model (Two Phases)
In traditional Git, this process requires two distinct steps:
1. **`git add .` (Staging):** Prepares and groups all related changes in the *Index*.
2. **`git commit -m "..."`:** Records the *staging* state as a new commit with a descriptive message.

#### The Jujutsu Model (Single Phase and Continuous Tracking)
In **Jujutsu**, there is no intermediate *staging* step. `jj` has already grouped and tracked the changes to the three files in real time in your current Working Copy (`@`).

To turn the active draft into this new official version (the equivalent of a Git commit), you only need to **describe the intent of the change**:

```Powershell
jj describe -m "feat: add letter D to the HTML files"
```
2. Advancing the Local Bookmark
```Powershell
jj bookmark move main --to "@"
```
3. Pushing to GitHub

```Powershell
jj git push -b main
```
![](_assets/image-20260810-134336-x8i6oi.png)

![](_assets/image-20260810-134956-ho8klt.png)

![](_assets/image-20260810-135024-na0f53.png)

![](_assets/image-20260810-135212-7nekvf.png)

## 🔍 4.3 Inspecionando o Estado (`git status` vs `jj status`)

After completing the commit and pushing the changes, if we run the traditional Git command:

```powershell
git status
```
```Plaintext
Not currently on any branch.
nothing to commit, working tree clean
```
![](_assets/image-20260810-140421-lvckvh.png)

💡 Understanding the Internal Behavior
In Git (detached HEAD): Git reports that the working tree is clean (nothing to commit), but indicates Not currently on any branch. This happens because Jujutsu points Git's HEAD directly at the active revision (@), operating without depending on the movement of Git's branch pointer.

In Jujutsu (`jj status`): Jujutsu shows that the previous commit has been consolidated and that a new blank revision is already ready and active in the working directory, waiting for the next changes.

2. View via Jujutsu (`jj status`)
```Powershell
jj status
```
```Plaintext
The working copy has no changes.
Working copy (@) : xpnlxtns 2c3f72da (empty) (no description set)
Parent commit (@-): yttrqkpk 82114ae1 main | feat: adiciona letra D aos arquivos HTML
```
![](_assets/image-20260810-140600-f6rso4.png)
💡 Conclusion
While Git ends the cycle by signaling that there is nothing pending, Jujutsu has already positioned the developer in a new blank draft (@), eliminating the need to run manual commands to begin the next change.


## 📜 Viewing the Project History (`git log` vs `jj log`)

In the *Viewing Project History* chapter, Vormittag teaches how to inspect the repository's change history.

---

### 1. In Traditional Git (`git log`)
When executing the Git command:

```powershell
git log
```
```Plaintext
commit 82114ae1d271814fc0716ec437f29b80a4a0b811 (HEAD, origin/main, main)
Author: Charles Duarte <140444382+linduarte@users.noreply.github.com>
Date:   Sun Aug 9 18:55:04 2026 -0300

    feat: add letter D to the HTML files
```
![](_assets/image-20260810-141509-swliff.png)

> $|$ Analysis: Git reads the history linearly up to the HEAD pointer. It shows that main and origin/main are perfectly synchronized at commit 82114ae1, but ignores the existence of the open draft maintained by Jujutsu.

2. In Jujutsu (`jj log`)

```Powershell
jj log
```
```Plaintext
@  xpnlxtns 140444382+linduarte@users.noreply.github.com 2026-08-10 13:49:00 2c3f72da [✓]
│  (empty) (no description set)
◆  yttrqkpk 140444382+linduarte@users.noreply.github.com 2026-08-10 13:48:21 main 82114ae1 [✓]
│  feat: adiciona letra D aos arquivos HTML
```
![](_assets/image-20260810-142022-2yl500.png)

💡 Advantages of Reading History with Jujutsu
State Clarity: `jj log` displays the open draft (@), sealed commits (◆), branch/bookmark pointers (main), and signature-verification icons [✓] in a single tree.

Transparent Mapping: It lets you see the Jujutsu Change ID (e.g. yttrqkpk) and the Git Commit Hash (e.g. 82114ae1) at the same time.

## 🔀 Branches in Git vs. Bookmarks in Jujutsu
### 1. In Traditional Git
A branch is a movable pointer to the latest commit in a sequence of changes.

You must create or check out a branch (`git checkout -b my-feature`) before you start working.

The history is centered around the branch name.

### 2. In Jujutsu (jj)
Everything is a revision (Commit in a Graph): Jujutsu does not require you to create a branch before modifying files. Any change creates a draft in a revision tree (Change IDs).

Bookmarks enter the picture: What Git calls a "branch," Jujutsu calls a bookmark.

A Jujutsu bookmark is simply a movable label that you assign to a specific commit when you want to mark a relevant point to send to a remote repository (such as GitHub) or organize team work.

## 🌿 7. The Branch Concept (`Git Branches` vs. `Jujutsu Bookmarks`)

In traditional Git, Vormittag defines a *branch* as an independent development line with its own commit history.

### 💡 The Paradigm Shift in Jujutsu

* **In Git:** You are required to create and switch to a branch (`git checkout -b`) **before** starting isolated work.
* **In Jujutsu:** Development is driven by **anonymous revisions in a graph**. You simply modify files in the draft (`@`). "Branches" are called **`bookmarks`** and work as named labels that you add to indicate relevant points or publish to a remote.

---

### 🛠️ Equivalent Command Mapping

#### 1. Create a new development line
* **Git:**
  ```powershell
  git branch minha-feature
```
Jujutsu:
```Powershell
jj bookmark create minha-feature
```

2. Switch to an existing line
Git:
```Powershell
git checkout minha-feature
```
Jujutsu:
```Powershell
jj new minha-feature
```
3. Move the label to the current work
Git:
(Happens automatically when creating a commit)

Jujutsu:
```Powershell
jj bookmark move minha-feature --to "@"
```

4. List all repository lines/labels
Git:
```Powershell
git branch
```
Jujutsu:
```Powershell
jj bookmark list
```
## 🔍 8. Comparing Versions (`git diff` vs `jj diff`)

In the *Comparing Versions* chapter, Vormittag explores the `git diff` command to inspect in detail the code changes made before consolidating a version.

### 💡 The Jujutsu Simplification

* **In Git:** You must switch between `git diff` (for unstaged files) and `git diff --staged` (for files added to the *index*), because the *Staging Area* exists.
* **In Jujutsu:** Because the draft (`@`) captures changes in real time, `jj diff` immediately displays all working-directory modifications relative to the parent commit, without intermediate flags.

---

### 🛠️ Equivalent Command Mapping

#### 1. Inspect working-directory changes
* **Git:**
  ```powershell
  git diff
  ```
Jujutsu:

```Powershell
jj diff
```
2. Inspect the changes of a specific commit
Git:
```Powershell
Jujutsu:
```
Jujutsu:
```Powershell
jj diff -r <change-id>
```
3. Compare two points in the tree (e.g. main with the current revision)
Git:
```Powershell
Jujutsu:
```
Jujutsu:
```Powershell
jj diff --from main --to "@"
```
## 🔀 9. Partial Changes and the Absence of the Staging Area

In the book exercise, Vormittag demonstrates a common Git case: make changes (Letter E), add them to the Staging (`git add`), and then make further changes (Letter F) without adding them.

### 1. In Traditional Git
`git status` shows two instances of the same changes:
* **Changes to be committed (staged):** The Letter E change.
* **Changes not staged for commit:** The Letter F change.

> **Git complexity:** The developer must inspect the code with `git diff` (for Letter F) and `git diff --staged` (for Letter E).

---

### 2. The Conceptual Gain in Jujutsu

Jujutsu **completely eliminates the Staging Area**. In the `jj` mental model, there is no need to track what is "staged" versus "unstaged."

#### How does Jujutsu solve the same problem more cleanly?
Instead of managing intermediate states in the same folder, you work with **stacked revisions**:

1. **Add Letter E** to the current revision (`@`) and record the intent:
   ```powershell
   jj describe -m "feat: add letter E to the HTML files"

Open a new revision (`jj new`) to isolate Letter F:

```Powershell
jj new -m "feat: add letter F to the HTML files"
```

🎯 Advantages of Jujutsu in this scenario:
Clean, Traceable History: Each feature gets its own native revision without mixing temporary states in the working copy.

No Intermediate Commands: You do not need to run `git add` or deal with accumulating "forgotten" changes in the index.

Simple Refactoring: If you later want to combine the Letter E and F changes into a single commit, simply use the `jj squash` command.

## ⏪ 10. Undoing Changes (`Git Undo` vs. `Jujutsu Undo`)

Vormittag presents the three classic scenarios for undoing changes in Git. Below, we compare Git's complexity with the simplicity of the Jujutsu model.

---

### 1. Undoing Changes in the Working Directory (Before Staging)
• **Scenario:** You modified files in the folder, did not like the result, and want to return to the previous state.
• **Git:**
  ```powershell
  git restore <arquivo>
  ```
   # Or the old command: git checkout -- <file>

Jujutsu:

```Powershell
jj restore <arquivo>
```
(If you want to discard ALL unsaved changes from the current working copy, simply use `jj restore` without arguments.)

### 2. Undoing Changes After Staging (Before Commit)
Scenario: You ran `git add` but decided not to include that file in the commit.

Git:
```Powershell
git restore --staged <arquivo>
# Or the old command: git reset HEAD <file>
```
Jujutsu:
Not applicable. Since Jujutsu has no Staging Area, you do not need a command to "remove from the staging area." The file is simply either modified or not modified in the current revision.

### 3. Undoing Commits / Consolidated Changes
Scenario: The commit has already been recorded and you need to go back.

Git:
```Powershell
# To undo the last commit while keeping the files intact:
git reset --soft HEAD~1

# To delete the last commit AND the changes in the files:
git reset --hard HEAD~1

# To create a new commit that cancels the previous one (useful for code already pushed to the server):
git revert <hash>
```

Jujutsu:
```Powershell
# To discard the current revision and create a new clean draft:
jj abandon

# To undo the LAST ACTION performed in Jujutsu (any action!):
jj undo
```
## 🛡️ The Great Power of Jujutsu: `jj undo` and the Safety Net
The greatest advantage of Jujutsu when undoing changes rests on two pillars:

`jj undo` Universal: Jujutsu has a true "Ctrl+Z" for version-control operations. If you accidentally run a command (such as changing a message, moving a bookmark, or resetting a commit), `jj undo` restores the exact state the repository was in before the command.

`jj operation log` (op log): Every action performed in jj generates a historical operation record. Even if you use `jj abandon`, nothing is truly lost. You can always navigate the operation history and recover any previous state.


## 🏷️ 11. Tagging Versions (`git tag` vs. `jj bookmark`)

In traditional Git, **Tags** are immutable markers for releases (e.g. `v1.0.0`).

### 💡 The Jujutsu Concept
Jujutsu automatically reads and imports Git tags. In the `jj` ecosystem, development markers continue to be managed through **`bookmarks`**:

```powershell
# Create the version bookmark on the current draft
jj bookmark create v1.0.0 -r "@"

# Push the tag/bookmark to GitHub
jj git push --bookmark v1.0.0
```

📁 12. Working with Files (Move, Delete, and Rename)
In Git, moving or renaming files requires specific commands (`git mv` / `git rm`) to update the index.

💡 Automatic Detection
Jujutsu detects filesystem changes in real time. You can rename, move, or delete files directly from PowerShell or VS Code:

```PowerShell
# Rename or delete directly in the operating system
Rename-Item antigo.html novo.html
Remove-Item obsolete_file.html
# Jujutsu automatically tracks the change in the draft (@)
jj status
```

🔀 13. Merging Histories and Conflict Resolution (Merge & Conflict Resolution)
This is one of the areas where Jujutsu stands out from traditional Git.

### 1. Code Merging (Merge)
Instead of checking out a branch and running a merge, Jujutsu creates a new revision combining multiple parents:

```Powershell
jj new main minha-feature
```
### 2. Conflict Resolution (First-Class Conflicts)
In Git: Conflicts interrupt the operation and block the working directory until everything is resolved.

In Jujutsu: Conflicts are stored in the history as valid states. You can record the revision with a conflict, switch to another task, and come back to resolve it later.

How to resolve conflicts in Jujutsu:
Open the file containing conflict markers in VS Code.

Adjust the text to the desired final version and save it.

Jujutsu detects the solution automatically and clears the conflict state:

```Powershell
jj status
```


