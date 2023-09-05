# Branch Management
Now that we've gotten our feet wet, let's find out how to perform some of the key actions related to Git. Throughout the article, I've bolded some terms that may be unfamiliar. This is where they come in. We're going to cover topics like **Branches**, **Pushing**, **Pulling**, **Committing**, and **Fetching**. Don't worry if you're not clear on these terms yet, by the end of this section, you'll have a better understanding of what they mean.

## What is a Branch?
From the beginning, we've talked about how Git takes a Snapshot of your codebase, and stores them in a local database. Branches are, effectively the place where these snapshots are stored. Any git repository can have countless branches, or it can have just one.

## Common Branch Actions
So what can you do with a branch? Well, when using Git, there are 6 actions you'll typically perform: **Checking Out**, **Adding**, **Committing**, **Pushing**, **Fetching**, & **Pulling**. In this section, we'll go over what each of these mean, and have you practice performing the action.

### Checking out
We now know that a branch is part of a database. So how do we retrieve it? Git has a simple command, `git checkout BRANCHNAME`. If you type this into the command line while in a Git Repository, it will check if a branch with a name matching the input Branch Name exists, and if so, change the state of your local Repository to match the state of the branch you've checked out.

Before we try this out, though, we need another branch. Our Sample-Template only has the one branch, `main`, so how can we test this out? Thankfully, the developers behind Git made this as easy as possible: In Git, checking out a branch covers both existing and non-existant branches. While `git checkout NAMEOFNONEXISTANTBRANCH` will give you an error, they added a flag to the command: `git checkout -b NEWBRANCHNAME`. The -b tells Git that you want to create a new branch based off of the current branch. So let's try this.

1. Open Git in your Sample-Template branch
2. Input `git checkout -b my-new-feature` and press Enter

You're now on your new branch! This is the point where, when working on a project, you would start working on a feature. Patience, though - we'll get to that soon enough. Let's say you wanted to make a different feature as well. We know that making a new branch bases the new branch-to-be off of the current one, so we don't want to be on our current Feature branch, otherwise things will get messy fast. Instead, let's navigate back to the `main` branch, and make a new branch from there:

1. Input `git checkout main` and press enter
2. Input `git checkout -b my-other-new-feature`

Now we've got three branches: The default `main` branch, our `my-new-feature` branch, and our other `my-other-new-feature` branch. And of course, you may be wondering, "Can I swap between my feature branches, or do I need to go back to `main` first? The answer is, you can switch to any existing branch from any other existing branch. Because we're not using `-b` to build a new branch, I can go to `my-new-feature` directly from `my-other-new-feature`, like so:

`git checkout my-new-feature`

Feel free to practice making more branches and swapping between them if you like, then we'll move on to Adding our changes to a branch.

### Adding & Committing
Now we want to add files to our branch. To do this, we'll need to understand how to do two things: Adding files and Committing changes. 

#### Git Status
Before I go into the idea behind these actions, I'm going to introduce you to a new command: `git status`. 

1. Input `git status` into your command line and press Enter

You'll be greeted with the following:
```bash
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

What we just did was check for the status of our current branch. If no files have been added, modified, or removed, this is the message we'll get. Let's take a look at what happens when we add a file.

1. Create a text file in our root `Sample-Template` folder, `Test.txt`.
2. Open it up and type a bunch of random characters (or let your cat step on your keyboard), then save the file.
3. In your command line, enter `git status`

This time, you'll see something like this:

[TODO: Insert Image Here]

Similar to what we had before, but we can see a new section, "Untracked  files," containing our brand new `Test.txt` file. So what's an Untracked File? Well, we know that Git tracks changes to our codebase in Branches, but what if we haven't submitted any changes to our Branch? Those changes won't be tracked by Git. Those files need to first be **Added**, and then **Committed**. But what if instead of making a new file, we changed one? 

1. Open up Readme.md using your preferred Text Editor/IDE
2. Make a change somewhere in the file - add text or delete a section.
3. In your command line, enter `git status`

Now you'll see this:

[TODO: Insert Image Here]

### Pushing

### Fetching and Pulling 

## Issue Tracking

## Pull Requests

## Recap

---

[<img align="left" src="https://img.shields.io/badge/Previous-Working_With_repositories-blue?style=for-the-badge">](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/_Modders-Guide-to-Git:-Working-with-Repositories)<img align="right" src="https://img.shields.io/badge/End-grey?style=for-the-badge">
