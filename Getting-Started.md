# Setting Up Your Mod
Though how you set up your mods will vary depending on what type of mod you're making, nearly every mod will start with these basic steps.

## Tools
Depending on how you set up your mod, you may need a variety of tools. However, you will always need the following tools:

* **Modder's Multitool.** This is how you'll access the game's files.
* **LSLib.** This provides various useful tools for modding, including converting localization files from .xml to .loca.
* **BG3 Mod Manager.** This is used for installing mods.
* **Text editor/IDE.** This is for editing your mods. We recommend VSCode, but you could also use Notepad++ or similar programs.

If you are building a mod for Community Library, you'll also need Git and a local fork of the Community Library.

When working with the Community Library, you will be adding the base components into it and building a separate Implementation Mod. To get started, make sure you've followed the steps outlined in our [How to Contribute](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/Making-Contributions) and [Setting up a Development Environment](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/Setting-up-a-Development-Environment) pages and have pulled your own copy of the Community Library.

Afterwards, make sure you have the latest code using the following steps:

1. Open Gitbash in your Community Library folder.
2. Input `get checkout main` to navigate to the main branch.
3. Input `git fetch && git pull` to make sure you have the latest version of the project.
4. Input `git checkout -b BRANCHNAME`, substituting `BRANCHNAME` with a descriptive name of your branch.

### File Layout
Whether you're using the Community Library or not, you'll need to set up a folder structure for your mod. This folder structure is read by Multitool when paking the mod and must match the game's folder structure for the mod to function. Which folders you use will depend on the type of mod you're making, but most mods will need the following folders.

```
ModName/ 
    ModName/
        /Localization/English/ModName.xml
        /Mod/ModName/meta.lsx
        /Public/ModName/...
```

If you're creating a mod in a language other than English, rename the `English` folder to whatever language you're using.