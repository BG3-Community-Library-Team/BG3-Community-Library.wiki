# A Modder's Guide to Git: A Primer on Version Control
Many mods for Baldur's Gate 3 are being uploaded on GitHub, and it's easy to see why that's the case: If you've looked through this repo, you can see everything that goes into the Community Library, without even needing to download it. Having a wiki attached means documentation is a step away, and reporting problems or requesting features is easy with the Issues tab. But how do you set it all up like this? What kind of technical know-how do you need? Why are other modders telling me to make a Pull Request, and how do I do that? These questions, and more, are what this guide aims to help you with.

## What is Version Control?
First, let's dive into the key concept that Github, and more specifically, Git, is design to solve: Version Control. Version Control is a way of managing different versions of your code, allowing you to quickly roll back to older versions of your code when something goes wrong. It also allows you to work on multiple parts of your mod at once, without worrying about one set of features breaking things when you want to test something. In a nutshell, Version Control keeps track of every change you make, storing it in a way that allows you to go back and forth, without risking losing hours or even days of hard work if something goes wrong. There are a few different types of version control, but one of the most common ones you'll see these days, and the one used by several BG3 Modders, is Git.

## Getting Started
Git is primarily handled via a Command Line Interface, though there are desktop and IDE GUIs for using it. This guide will walk you through using it from the Command Line - once you're comfortable with the concepts I explain here, feel free to explore these if you prefer. Install and/or prepare the tools below, and then we'll get into some of the ideas behind Git.

## Tools
- ***[Git](https://git-scm.com/downloads/):*** If you're modding on a Mac or Linux machine, chances are, you already have this. If you're on Windows, you'll need to install Git
- ***[A Github Account](https://github.com/):*** We'll be explaining Git through the lens of GitHub, one of the more commonly seen Git Repository sites, and the one used most often by BG3 Modders.
- ***A Text Editor:*** I recommend using [VSCode](https://code.visualstudio.com/) for modding, however [Notepad++](https://notepad-plus-plus.org/) and even just plain Notepad work fine.

## The Difference between Git and GitHub
You may be wondering, "Git? GitHub? Isn't it all the same thing?" They go hand-in-hand, but are two separate things. Let's go over what these two tools are, and then we'll get into how to use them together.

### Git
Before we get into what Git is, let's look at the [official description](https://git-scm.com/) from their site:
> Git is a [free and open source](https://git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

Okay, truthfully, that's not especially descriptive for the average modder who hasn't worked with Git before. And for those of us that have worked with it, whether in our careers or in our hobbies, the knowledge of it really amounts to "This is what is used." At the end of the day, it's a Version Control System which keeps track of your changes based on snapshots of your existing code. It's primarily used via a Command-Line Interface - `Command Prompt` or `Power Shell` for Windows users, `Terminal` for Mac & Linux users. It's designed in a way that  makes it difficult to permanently lose data - as long as the repository exists, you have a way to retrieve different versions of your code, on and offline. 

The Workflow of using Git can be explained in three steps:

1. You modify files in your **Local Repository**.
2. Out of all the files you've modified, you add just the files you want to have stored as part of the snapshot of your codebase.
3. You perform a **commit**, storing a snapshot of your modified codebase into a database held within your Local Repository.

We'll go further into the bolded topics later in this guide.

### GitHub
Having repositories is great, but without a central online location to store your repositories, the benefits are limited - you can't access your repository from other devices, it's more difficult to show what you're doing if you need help, collaboration gets messy, as you have to rely on sharing your files via USB, Disc, Email, or some other file transfer method. None of these are ideal. 

Enter GitHub.

GitHub is essentially a Cloud Storage service, but instead of backing up valuable photos and videos, it's aimed specifically at Git Repositories. Using Git, you can **clone** an existing project, **push** your changes, and **pull** the changes made by others. You can even create your own projects. It's made to be as seamless as possible.

Now that we understand what Git and GitHub are, let's dive into how to use them together.

## Working With Repositories
In this section, we'll guide you through the process of Creating, **Forking**, and **Cloning** Repositories. Some of these terms you might not understand just yet - that's okay. By the end of this section, it will be much more clear.

### What is a Repository?
To put it simply, a Repository, often shortened to "Repo," is a location in which your code managed by git is stored. When you tell Git to manage a specific folder, that folder becomes a Repository of the information held within it. Every change that you save to Git is stored locally, tracked, and easily-accessible to you at any time. But before we can make use of these benefits, we need to *tell* Git that we want to track our folder. So let's get started:

### Initializing a Repository from the Command Line
What we want to do right now is to create a folder, and then have it's contents be tracked by Git. So let's get started!

1. Navigate to your `Documents` folder
2. Create a new folder, name it `Git Guide`.
3. In your newly created folder, create another folder titled `Initializing a Git Repo`
4. Enter your new folder, and open your Command Line Interface:
   - Windows: Right click in the folder contents part of the window, and select `Git Bash here`
   - Mac/Linux: Control-click the folder in the path bar, and select `Open in Terminal`
5. Type in `git init`

You should see the following message:
> Initialized empty Git repository in FILEPATH HERE

If you have the OS option to show hidden files enabled, you will also see that there's a new `.git` folder in your folder

Congratulations, you've created your first Git Repository! It's a little bit empty right now, but soon we'll show you how to make use of it. First, let's look at another option: Cloning a Repo.

### Cloning
We've already created our own local repository, but what if we want to work with an existing Repo instead? This is where Github comes in. Follow [this link](https://github.com/BG3-Community-Library-Team/Sample-Template). It'll take you to our Sample Mod Template. Let's take a minute to look at the GitHub UI. Feel free skip forward until the [Cloning The Repo](#cloning-the-repo) section if you want.

#### The GitHub UI: Header
![GitHub UI: Header - Shows the Tab bar for GitHub, specifically the tabs titled "Code," "Issues," "Pull Requests," "Security," "Insights," and "Settings"](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/blob/main/WikiRes/Git/img/GitHub%20Header.PNG)

The first thing to pay attention to here is the Header. At the top of the screen, you'll see the author & name of the Repository, in this case, "BG3-Community-Library-Team" and "Sample-Template." Beneath that, we can see a few sections, `Code`, `Issues`, `Pull requests`, `Security`, `Insights`, and `Settings.` What are these tabs for?

- ***Code:*** This is the default section. It will show a section containing the code in your Repository, what **branches** are available, an "About" section, and the Readme file, if any.
- ***Issues:*** This tab will open up a new page, showcasing any issues or feature requests that may exist.
- ***Pull requests:*** Similarly to Issues, this opens up a new page, showcasing any **Pull Requests**, which are contributions to your mod, either from other modders, or from your own separate branches.
- ***Security:*** This page shows the security policies set for the Repository.
- ***Insights:*** This won't be important for most, but for data nerds, it'll be an interesting place to check out statistics about your Repository.
- ***Settings:*** This details the settings available for your Repository

#### GitHub UI: Actions
![Image shows the Actions bar on GitHub, specifically the buttons titled "Edit Pins," "Watch," "Fork," and "Star."](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/blob/main/WikiRes/Git/img/GitHub%20Actions.PNG)

Here you'll see a few actions: `Watch`, `Fork`, and `Star`. The `Edit Pins` button appears only on your own uploaded Repositories.

- ***Edit Pins:*** This allows you to pin the Repository to your GitHub profile, either publicly or privately, to make it easier to access the Repo.
- ***Watch:*** Let's you keep an eye on the Repository, tracking updates on your GitHub homepage.
- ***Fork:*** This effectively duplicates the Repository under your account - useful when you want to use the Sample Template as a basis for your own mod, or if you want to contribute to another project. More on Forks in a bit.
- ***Star:*** Starring a Repository is kind of like bookmarking it, and shows support for the Repo.

#### GitHub UI: Contents
![Image shows the Contents section of the Code tab on GitHub - specifically the Branch Selector, the "Go to file," "Add file," and "Code" buttons, and the Contents of the currently selected branch.](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/blob/main/WikiRes/Git/img/GitHub%20Contents.PNG)

The Contents section is the main part of the page you'll typically see. This has several components to it: The **Branch** Selector, a list of branches and tags, the `Go to file`, `Add File`, and `Code` buttons, a banner showing the latest **commit**, as well as the list of latest commits, and then a view of all the files within currently selected branch of the Repository.

- ***Branch Selector:*** We haven't discussed Branches directly yet, but we've seen the idea of them earlier in the article. As mentioned when talking about Version Control and Git, the idea is that you save snapshots of your code in a database to easily retrieve later. Branches themselves are snapshots of your code at a certain point. You can have multiple branches at a time, with different additions and subtractions your codebase as a whole. `main` is typically the default branch, and if other branches exist, you'll be able to see what the codebase looks like in those branches by selecting a different Branch from the selector

- ***Go to file:*** The Go to File button opens up a new page in your Repository, allowing you to search for specific files throughout the Repository and all its branches.

- ***Add file:*** This button gives you the option to create a brand new file, or upload files from your computer. Typically, you won't need or even want to use this, as Gitbash, which we installed earlier, is much easier to work with.

- ***Code:*** This green button opens up a dropdown, giving you the ability to **Clone** the repository(more on that in a minute), open with GitHub's Dekstop Application, or download it as a `.zip` file. Typically, you'll just use it to clone the repo or to get what's called the **remote**: that URL in the center of the dropdown. There's different sections for HTTPS, SSH, and GitHub CLI. For this guide's purposes, we'll stick with the SSH section.

- ***Commits:*** Beneath the section we just talked about it a header, displaying the username of the last person to make a chane, a description of what was changed, and a "# commits" link that will allow you to see the complete change history of the Branch.

- ***Contents:*** Finally, below the Commits header, you can see and navigate through all the files and folders in the repository, be they Code, Images, or even just Readmes.

#### GitHub UI: Sidebar
![Image shows the Sidebar of a GitHub Repository](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/blob/main/WikiRes/Git/img/GitHub%20Sidebar.PNG)

The Sidebar shows useful details about the Repository - A link to a readme and the current license of the project, a link to activity statistics for the project, the amount of stars, watches, and forks, and a link to the latest Release of the project.

#### GitHub UI: Readme
![Image shows the ReadMe of the Sample-Template Project on GitHub](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/blob/main/WikiRes/Git/img/GitHub%20ReadMe.PNG)

Finally, we have the Readme. In any Repository, you'll often find a file called `Readme.MD` (Note: `MD` means `MarkDown`, a type of syntax that GitHub supports, which makes it easy to format text for display online). This section of the UI auto-loads the Readme file, so anyone can, at a glance, get an idea of how to use the project.

#### Cloning The Repo
Now that we understand how to initialize a Repo, let's take a look at cloning a repo from GitHub. First, let's make sure we have git open:

1. In your file manager, navigate to the "Git Guide" folder we created earlier, and open Git here.
2. Switch to your web browser, and navigate to the Sample Template link from the beginning of this section.
3. Click on the Green `Code` button, and copy the URL-like line in the middle of the dropdown.
4. Switching back to Git, enter in `git clone`, followed by a space, and then the link you just copied, then hit Enter. It will look something like this:
```bash
git clone git@github.com:BG3-Community-Library-Team/BG3-Community-Library.git
```

The console will display some progress text, and you should have a new folder, "Sample-Template." Now, let's use the console to bring Git into the folder:
1. Type in Git `cd Sample-Template`, and hit Enter

You'll now see the that you're in a repo. Input `get branch` to see what branch you're on - it should respond with `* main`.

#### Recap
By this point, we understand the difference between Git and GitHub. We've learned what Version Control is, and how Git's focus is to take and store snapshots of a codebase. We've familiarized ourselves with the GitHub UI, installed Git, learned how to create a Repository from Scratch, and learned how to clone down an existing Repository. Next, we'll cover topics relating to Branches: What a branch is, how to create a snapshot of your code, and switch away to a different Branch. How to upload and download from GitHub using Version Control.


## Branch Management


### Adding

### Committing

### Pushing

### Fetching and Pulling 

## Issue Tracking

## Pull Requests