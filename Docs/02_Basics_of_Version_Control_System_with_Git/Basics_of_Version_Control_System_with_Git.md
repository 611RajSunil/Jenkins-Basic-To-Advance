# Basics_of_Version_Control_System_with_Git

## Table of Contents

- [Introduction](#introduction)
- [Source Code Management(SCM)](#Source-Code-Management-SCM)
	- [Source Code Management:Benefits](#Source-Code-Management-Benefits)
- [What Is a Version Control System (VCS)?](#What-Is-a-Version-Control-System-VCS)
	- [VCS vs. SCM](#VCS-vs-SCM)
	- [Key Concepts of a VCS](#Key-Concepts-of-a-VCS)
	- [Role of VCS in DevOps Lifecycle](#Role-of-VCS-in-DevOps-Lifecycle)
	- [Types of VCS](#Types-of-VCS)
	- [Tools for VCS and its overview](#Tools-for-VCS-and-its-overview)
- [Introduction to Git as a VCS](#Introduction-to-Git-as-a-VCS)
    - [What Is Git?](#What-Is-Git?)
	- [Purpose of Using Git](#Purpose-of-Using-Git)
	- [Git vs GitHub](#Git-vs-GitHub)
	- [Git Lifecycle](#Git-Lifecycle)
	- [Basic Git Commands](#Basic-Git-Commands)
	- [Git Snapshots](#Git-Snapshots)
	- [Git Repositories](#Git-Repositories)
	- [Git Index](#Git-Index)
	- [Cloning a Remote Git Repository](#Cloning-a-Remote-Git-Repository)
- [Working with Remote Git Repositories](#Working-with-Remote-Git-Repositories) 
	- [Pushing Changes into a Git Repository](#Pushing-Changes-into-a-Git-Repository)
	- [Git Push](#Git-Push)
	- [Pulling from a Remote Git Repository](#Pulling-from-a-Remote-Git-Repository)
		- [Git Fetch](#Git-Fetch)
		- [Git Pull](#Git-Pull)
	- [Push and Pull Workflow in Git](#Push-and-Pull-Workflow-in-Git)
	- [Forking in Git](#Forking-in-Git)
	- [Forking vs. Cloning](#ForkingvsCloning)
	- [What Is a Pull Request?](#What-Is-a-Pull-Request?)
		-[Creating a Pull Request](#Creating-a-Pull-Request)
- [Branching and Merging in Git](#Branching-and-Merging-in-Git)
	- [Branching in Git](#Branching-in-Git)
	- [Purpose of Branching](#Purpose-of-Branching)
	- [Git Branching Model](#Git-Branching-Model)
	- [Operations in Branching](#Operations-in-Branching)
	- [Branch Commands](#Branch-Commands)
		- [Switching Branches in Git](#Switching-Branches-in-Git)
	- [Merging Branches in Git](#Merging-Branches-in-Git)
	- [Merge Conflicts in Git](#Merge-Conflicts-in-Git)
 - [Summary](#Summary)
 
 ## Introduction

Welcome to **02_Basics_of_Version_Control_System_with_Git**. Before diving into Jenkins itself, it’s important to understand the **Basics of Version Control System with Git** and how modern build and automation practices evolved.

In this lecture, we will:

* Utilize a version control system to identify and understand its key components for tracking changes in software projects
* Create and clone GitHub repositories to understand the fundamentals of repository management and version control
* Use the git push command to upload changes from a local repository to a remote Git repository
* Create a pull request to propose merging the changes into a remote GitHub codebase
* Apply branching and merging techniques to facilitate simultaneous collaboration in project development
* Utilize the Git commands to create and switch to a new branch simultaneously to streamline a Git workflow
* Assess and resolve basic merge conflicts in a version control system by addressing the differences between conflicting code blocks

---

## Source Code Management (SCM)

It is a system used to manage changes to source code over time.

👉 Track modifications to a source code repository and monitor changes made to the code
👉 Maintain a running history of changes to a codebase
👉 Manage code revisions and updates

### Source Code Management: Benefits

These are a few major benefits of a source code management system:

 ⭕ **Work together in teams:** Enables collaborative coding without conflicts
 
 ⭕ **Version history:** Tracks changes in version history for easy retrieval
 
 ⭕ **Generate release notes:** Automates the generation of release notes, saving time and effort
 
 ⭕ **Backup of code:** Ensures centralized storage in SCM for code backup and easy access

---

## What Is a Version Control System (VCS)?
	
It is a system that records changes to a set of files over a period to recall specific versions. It is used to store every version of an image or layout.

![Alt text](/Docs/images/VCS.png)

### VCS vs. SCM

| **Aspect**             | **VCS**                                    | **SCM**                                            |
| ---------------------- | ------------------------------------------ | -------------------------------------------------- |
| **Focus**              | Manage file versions                       | Manage file versions along with collaboration      |
| **Purpose**            | Tracks changes in files                    | Tracks changes and facilitates collaboration       |
| **Usage**              | For code versioning and collaboration      | For managing source code across development phases |
| **Examples**           | Git, SVN, Mercurial                        | GitLab, GitHub, Bitbucket                          |

### Key Concepts of a VCS

⭕ **Repository** --> Maintain a central location that stores and displays all project versions and history

⭕ **Branching** --> Enable parallel development for multiple versions of a project to coexist

⭕ **Tagging** --> Create named markers for specific points in the project history

⭕ **Merging** --> Combine changes from one branch into another

⭕ **Commit** --> Save changes into the version history with a description

⭕ **Cloning** --> Create a local copy of a remote repository

⭕ **Forking** --> Create an independent copy of a repository

⭕ **Pull request** --> Propose changes to merge from one branch or fork into another

⭕ **Annotate** --> Identify who made specific changes in the code

⭕ **Rollback or Revert** --> Return to a previous state of the codebase

⭕ **Stash** --> Save changes temporarily that are not ready for committing

⭕ **Changelog** --> Document all the changes made to a project

### Role of VCS in DevOps Lifecycle

Version Control Systems play a pivotal role in the DevOps lifecycle by enabling efficient collaboration and streamlined code management. VCS enables seamless integration, faster
recovery, and collaboration in the DevOps lifecycle. Below are the phases of the DevOps lifecycle where VCS plays a crucial role: 

![Alt text](/Docs/images/RoleofVCS.png)

**1. Planning phase** Organize tasks and document progress to track changes and maintain version history.

**2. Design phase** Facilitate collaboration on software blueprints, design, and iterate system architecture.

**3. Development phase** Manage code, version control, and collaboration among developers during coding and testing.

**4. Testing phase** Track code changes, manage test scripts, and ensure test coverage for software testing.

**5. Release phase** Prepare for deployment, tag versions, and manage release branches for deployment activities.

**6. Support phase** Manage bug fixes, track issues, and maintain code stability post-deployment for ongoing support and maintenance.

### Types of VCS

Below are three main types of version control systems:

⭕ *Local version control systems* --> For storing changes locally before pushing them to a single code version.

⭕ *Central version control systems* --> For hosting various code versions in a central repository to access and manage changes.

⭕ *Distributed version control systems* --> For mirroring the central repository history in each local repository to ensure robustness for easy retrieval.

### Tools for VCS and its overview

**Git** --> is a version control system for tracking code file changes and is generally used for source code management in software development.

 • Employs distributed version control system
 • Minimizes memory footprint
 • Manages changes in any file
 • Is utilized by major companies like Google, Facebook, and Microsoft

**GitHub** --> provides a web-based Git repository hosting service that provides a web interface to upload files.

 • Facilitates code collaboration and version control
 • Tracks code modifications and history
 • Allows correction of mistakes by reverting changes made to the codebase
 • Supports collaboration among team members

**Bitbucket** is a professional Git repository management solution for teams, centralizing repository management, source code collaboration, and development guidance.

 • Offers code collaboration platform by Atlassian
 • Supports code branches for parallel development
 • Allows in-line comments and debate for code review
 • Enables pull requests for code contribution and review

**GitLab** is a service that provides remote access to Git repositories.

 • Provides internal management of git repositories
 • Keeps the user code private
 • Deploys the change on the user code
 • Provides user-friendly web interface layer

---

## Introduction to Git as a VCS

### What Is Git?

Git is an open-source distributed version control system used for tracking changes in source code during software development. It allows multiple developers to work on the same project simultaneously, facilitating collaboration and enabling efficient management of changes to the codebase.

![Alt text](/Docs/images/git.png)

### Purpose of Using Git

1. Track changes and revert to previous versions
2. Allow collaboration without conflicts
3. Provide branching and merging feature
4. Manage the development of large projects efficiently 

### Git vs. GitHub

| **Git**                                                        | **GitHub**                                                  |
| -------------------------------------------------------------  | ----------------------------------------------------------- |
| It is a version control system installed on the local system   | It is a web-based online Git hosting service                |
| It has a command line interface (CLI)                          | It has both GUI and CLI                                     |
| It tracks changes in files locally                             | It tracks changes by hosting Git repositories               |
| It offers no built-in user management                          | It offers built-in user management and access control       |
| It is free and open-source                                     | It has a free tier with paid plans for additional features  |

### Git Lifecycle

![Alt text](/Docs/images/gitlc.png)

### Basic Git Commands

Below are some commonly used Git commands that can perform various version control tasks

| **Command**                                      | **Operation**                                                                         | 
| ------------------------------------------------ | ------------------------------------------------------------------------------------- | 
| **git add .**                                    | Commits all stage changes at once                                                     | 
| **git commit -m "[commit message]"**             | Records staged changes with a descriptive message                                     | 
| **git status**                                   | Shows the status of your working directory                                            | 
| **git pull**                                     | Fetches changes from a remote repository and integrates them into the current branch  | 
| **git push**                                     | Uploads local branch changes to a remote repository                                   | 
| **git remote add [remote name] [remote URL]**    | Links local repository to a remote one                                                | 
| **git fetch**                                    | Retrieves changes from a remote repository but doesn't merge them                     | 
| **git remote -v**                                | Shows a list of remote repositories associated with the current project               | 
| **git merge [branch name]**                      | Combines changes from the specified branch into the current branch                    | 
| **git branch**                                   | Lists all branches in the repository, highlighting the current branch                 | 
| **git log**                                      | Displays a chronological list of commits with their details                           | 
| **git tag [tag name]**                           | Creates a named reference to a specific commit, often used for versioning             | 

### Git Snapshots

A Git snapshot refers to a *commit*. Every time a commit occurs, it captures a complete picture of the entire project's state, including all files and staging status. It allows Git to function like a miniature file system, with a set of snapshots, distinguishing it from other VCS. These snapshots are kept in a sub-folder named **.git**.

![Alt text](/Docs/images/gitss.png)

### Git Repositories

A Git repository is a central storage location that keeps track of changes made to a set of files. It is initialized using the command **git init** inside the project directory.

The **.git** folder contains all necessary data regarding commits, remote repository addresses, and so on below are some important sub-directories:

👉 **hooks** --> This folder contains scripts that run at specific points of a Git workflow.

👉 **objects** --> This folder acts as an object database of Git that stores all the different versions of files. 

👉 **refs** --> This folder stores references to specific commits and branches.

👉 **HEAD** --> The files contain references to the current branch of a Git repository.

👉 **index** --> This file stores staging information in a binary form.

### Git Index

The Git index is the staging area or cache that acts as an intermediate zone between the working directory and the Git repository. It is a stage to select and review the changes before commit.

![Alt text](/Docs/images/gitindex.png)

#### Creating a Local Git Repository

![Alt text](/Docs/images/gitrepo.png)

#### Creating a Remote GitHub Repository

![Alt text](/Docs/images/githubrepo.png)

### Cloning a Remote Git Repository

It is the process of creating a copy of an existing repository from a remote server onto the local machine to get a local repository. This local repository is not linked with the main remote repository; hence, it is not synchronized with the main repository until done manually.

![Alt text](/Docs/images/clonegitrepo.png)

---

## Working with Remote Git Repositories

### Pushing Changes into a Git Repository

Pushing changes into a Git repository refers to uploading the local code changes to a remote repository, hosted on a platform like GitHub or GitLab. Below is the process of pushing changes into the remote Git repository from the local repository:

**1. Make local changes** --> Edit code files in the local working directory

**2. Stage the changes** --> Use *git add* command to stage the changes for commit

**3. Commit the changes** --> Run the *git commit* command to commit changes

**4. Push Changes** --> Use the *git push* command to update the changes

### Git Push

**SYNTAX : git push remote <branch_name>**

| **Command**                    | **Operation**                                                         | 
| ------------------------------ | --------------------------------------------------------------------- | 
| **<repository>**               | Specify URL or name of destination remote repository                  | 
| **<refspec>**                  | Specify local branch mapping to remote repository                     | 
| **-a or --all**                | Push all local branches to respective remote tracking branch          | 
| **-u**                         | Set the upstream branch for the local branch                          | 
| **--tags**                     | Push all local tags along with their branches                         | 
| **--force**                    | Force the push of all the local commits                               | 
| **-n or --dry-run**            | Simulate the push command without performing                          | 
| **-v or --verbose**            | Provide more detailed output during the push process                  | 

### Pulling from a Remote Git Repository

Pulling in Git refers to the process of downloading the latest changes from a remote repository and integrating them into the local repository. There are two main ways to retrieve changes from a remote Git repository:

👉 **Git fetch** --> This command downloads the latest changes from the remote repository but does not automatically merge them with the local branch.

👉 **Git pull** --> This command downloads the changes from the remote repository and automatically merges them with the working directory.

#### Git Fetch

The **git fetch** command downloads the latest commits, objects, and refs from the main branch of the remote Git repository in the local **.git** directory. This does not modify the working directory. After reviewing the remote changes, the git merge origin/master command can be used to merge changes in the local repository.

![Alt text](/Docs/images/gitfetch.png)

| **Command**                               | **Operation**                                                         |  **Usage**                                          |
| ----------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------- |
| **git fetch <remote_repository_URL>**     | To fetch the complete remote repository of the codebase, the **git fetch <remote_repository_URL>** command is used     | Fetch the complete remote repository	   |
| **git fetch <branch_URL> <branch_name>**  | To fetch a specific branch from a repository, the **git fetch <branch_URL> <branch_name>** command is used             | Fetch a specific branch   |
| **git fetch -all**                        | To fetch all the branches of a repository simultaneously, the **git fetch -all** command is used                       |  Fetch all branches    |
| **git fetch origin**                      | To add new updates from the codebase to the local repository, the **git fetch origin** command is used                 | Fetch new updates  |

#### Git Pull

The git pull command integrates changes from a remote repository into the local working directory by performing fetching and merging.

**SYNTAX : git pull <option> [<repository URL><refspec>...]**

![Alt text](/Docs/images/gitpull.png)

### Push and Pull Workflow in Git

The following shows a typical workflow that occurs in Git for tracking and managing files using add, commit, push, and pull: 

![Alt text](/Docs/images/pushandpullingit.png)

### Forking in Git

Below are the Purpose of forking

👉 To propose modifications or bug fixes without affecting the original project

👉 To experiment with new features or explore different development paths 

👉 To create a customized version of the software while referencing the original code

### Forking vs. Cloning

| **Forking**                                                           | **Cloning**                                                                      |
| --------------------------------------------------------------------  | -------------------------------------------------------------------------------- |
| Forking allows individuals to create a copy of the original project   | Cloning makes a local copy of the original project which developers do not own   |
| Forking is often used in open-source development                      | Cloning is often used for development within an organization                     |
| Forking does not affect the original repository                       | Cloning maintains a direct connection to the original repository                 |

### What Is a Pull Request?

A pull request in Git is a method used to propose changes made to a codebase and request that they be merged into another branch, typically the main or master branch

![Alt text](/Docs/images/pr.png)

#### Creating a Pull Request

Below are the steps to create a pull request

![Alt text](/Docs/images/cpr.png)

---

## Branching and Merging in Git

### Branching in Git

A Git branch is a lightweight movable pointer to the commits. It allows developers to create isolated copies of the codebase at specific points of the development line within the project. It enables the developers to experiment with new features, fix bugs, or collaborate on different parts of the project without affecting the main codebase.

![Alt text](/Docs/images/branchingingit.png)

### Purpose of Branching

The primary purpose of branching in Git is to create isolated environments for development within the project. Additionally, here are some key reasons to use branches:

👉 **Experimentation and feature development:** It provides developers with separate space to test and experiment with new software features.

👉 **Collaboration and parallel development:** It allows developers to work simultaneously without conflicts or overwriting.

👉 **Version control and code history:** It allows tracking of changes, reverting to previous versions, and understanding the evolution of the codebase.

👉 **Deployment strategies:** It can be used to create separate environments for deployment purposes.

### Git Branching Model

A Git branching model or Git flow is a set of guidelines or conventions that define how to create, manage, and use branches in a Git workflow.
**note:** It primarily has main, develop, feature, hotfix, and release branches.

![Alt text](/Docs/images/gitbranchmodel.png)

| **Branch**                      | **Action**                       |  **Purpose**                                                                                       |
| ------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------  |
| **Main**                        | Mainline for stable releases     | The deployment of the final code to the pre-production and production environment	              |
| **Develop branch**              | Feature development              | Developers create feature branches and submit pull requests to merge the features                  |
| **Feature branch**              | Feature development              | Developers work on features in these branche                                                       |
| **Release branch**              | Release preparation              | The release branch from the develop branch is used for staging deployment and release preparation  |
| **Bugfix branch (if needed)**   | Bug fixing                       | If bugs are found in staging, a bugfix branch is created from the release branch to fix the bugs   |
| **Hotfix branch (if needed)**   | Hotfix bugs                      | The issues found in pre-production or production are fixed in the hotfix branch                    |

### Operations in Branching

| **Operation**              | **Description**                                                                | 
| -------------------------- | ------------------------------------------------------------------------------ | 
| **Create a branch**        | The first step is to create a branch from the main branch of the codebase.     | 
| **Merge a branch**         | The merging of branches is done after working on a specific feature            | 
| **Delete a branch**        |  An existing branch can be deleted when the branch has done its job.           | 
| **Checkout a branch**      |  It refers to switching from one branch to another in a remote repository      | 

### Branch Commands

**NOTE:** To create a new branch and switch to it, execute: $ **git checkout -b<branch-name>**

| **Command**                      | **Description**                                 | 
| -------------------------------- | ----------------------------------------------- | 
| **git branch <branch name> **    | Creates a new branch                            | 
| **git branch**                   | Lists all branches in the current repository    | 
| **git checkout <branch name>**   |  Lists all branches in the current repository   | 
| **git merge <branch name>**      |  Merges two branches                            | 
 
 #### Switching Branches in Git
 
 Switching branches in Git is a fundamental concept for managing the development workflow. It isolates the changes that the developer is working on and seamlessly switches between different functionalities.
 
 There are two Git commands that are used to switch between branches:
 
 **git checkout** This command enables the switching of branches by updating the files in the working tree to match the version stored in the desired branch.
 
 **git switch** This command enables switching the current HEAD branch. It's a relatively new feature, offering a simpler alternative to the traditional checkout command.

**Git HEAD** HEAD is used to represent the current snapshot of a branch. For a new repository, Git will, by default, point HEAD to the master branch. Changing where HEAD is pointing will update your current active branch.

![Alt text](/Docs/images/githead.png)

Below are the Git commands to switch between branches within a Git repository

| **Git operations**                         | **git checkout**                 |  **git switch**                       |
| ------------------------------------------ | -------------------------------- | ------------------------------------  |
| To switch from one branch to another       | **git checkout <branchname>**    | **git switch <branchname>**	        |
| To create a new branch and switch to it    | **git checkout -b <branchname>** | **git switch -c <branchname>**        |

### Merging Branches in Git

Merging branches in Git is a technique for integrating changes from different development lines into a single branch. The Git merge combines multiple sequences of commits into one unified history. In most of the cases, git merge is used to combine two branches.

![Alt text](/Docs/images/MBingit.png)

Below shows the process of merging branches in a Git repository

**1. Identify branches** Determine the branches to merge

**2. Switch branches** Use *git checkout* or *git switch*

**3. Merge command** Run the *git merge <branch_name>* command

**4. Resolve conflicts** Resolve the merge conflicts

**5. Commit merge** Stage the changes and commit the merge

### Merge Conflicts in Git

Merging branches in Git integrates changes into the codebase, but sometimes conflicts arise when different branches modify the same lines of code

![Alt text](/Docs/images/MCingit.png)

## Summary

👉 A source code management system is used to track modifications to a source code repository and facilitate collaboration among development teams.

👉 Version control systems track changes to files over time, enabling collaboration and rollback

👉 Git is an open-source distributed version control system used for tracking changes in source code during software development

👉 Git snapshots are like a miniature file system, with a set of snapshots of every commit

👉 A Git repository serves as a central storage location that records and tracks changes made to a collection of files

👉 The primary purpose of branching in Git is to create isolated environments for development within the project


