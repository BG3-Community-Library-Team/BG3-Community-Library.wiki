You will find it useful to have a development environment ready for making contributions to the Community Library or building a mod on your own. You can, of course, rough it with Notepad, but a few specific tools will make your life much, much easier.

### [BG3 Modder's Multitool](https://github.com/ShinyHobo/BG3-Modders-Multitool)
This makes the process of mod-making significantly easier. It automatically builds your mods (known as paking), indexes your game files (making searching game files easier), and will soon have a powerful Mod Editing GUI component. It can also generate GUIDs for you.

### [Export Tool](https://github.com/Norbyte/lslib/releases) v. 1.18.5 or higher
This is an important tool to have when modding Baldur's Gate 3. It performs various functions related to modding. One of its most important features is converting localization .xml files to .loca.

### [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager)
This simplifies the mod installation process. You can drag the .zip file of a mod into this program, and it will install it automatically for you. All you have to do is drag it from the inactive load order to the active load order, click Save, and click Export. You can also adjust the load order of your mods, which prevents conflicts and ensures functionality between mods that depend on other mods to function.

### [Git](https://git-scm.com/downloads/)
Because we're using Github, Git is the preferred version control system for this project. If you don't have Git, we highly recommend it as a way to handle versioning and manage your code. It's a lifesaver. If you're making a mod without the Community Library, you don't *need* Git. But if you plan to upload your mod to Github regardless, it's still useful to have.

### [Visual Studio Code](https://code.visualstudio.com/) (or [Notepad++](https://notepad-plus-plus.org/downloads/))
Visual Studio Code(VSCode) is the preferred file editor for this project. Notepad++ works, as does Notepad (though you'd be doing yourself a disservice), but VSCode shines due to many different features:
- The [UUID Generator](https://marketplace.visualstudio.com/items?itemName=motivesoft.vscode-uuid-generator) add-on adds a keyboard shortcut (Alt+Shift+U) to generate a GUID. When working with .lsx files, this is a massive timesaver. You can make GUIDs while coding rather than shifting to another page or application to generate and copy one.
- The [BG3 Text Support](https://marketplace.visualstudio.com/items?itemName=chromosome16.bg3-text-support) add-on automatically applies colorization for Data items (often stored in .txt files). This makes it easier to spot faulty data entries and just generally makes coding easier on the eyes. It includes syntax highlighting, auto-formatting, and customization capabilities.
- VSCode has a Project Folder Sidebar. You can designate which folder is your Project folder, and it will display a tree view of all folders and files within the Project folder. This makes it easier to get to or create the file you need. By selecting your main modding folder, you can view any unpaked data files from the game in the Multitool's folder.
- VSCode autofills commands across files. For example, if you've added a status entry in `CL_Status_BOOST.txt`, you can start typing it and select the full name from a list. It can also search every file in a project at once. This is especially useful if you need to find and replace every instance of a UUID.
- VSCode can display multiple files at once in the same window. Notepad++ can display up to 2 files side-by-side. I'm not really sure if Atom has a limit, but it can display at least 8 files at once. I find a three file layout works best for me.
- VSCode has Github integration built in, letting you to fetch, change branches, and more, all from within the editor. This can be especially useful if you're not a fan of using git via the command line.

![VSCode in action](https://i.imgur.com/Wi9zXr0.png)

---

[<img align="left" src="https://img.shields.io/static/v1?label=Previous&message=Remote+Branch+Management&color=blue&style=for-the-badge">](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/_Modders-Guide-to-Git:-Remote-Branch-Management)  [<img align="right" src="https://img.shields.io/static/v1?label=Next&message=Creating+Your+Folder+Structure&color=2ea44f&style=for-the-badge">](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/Creating-Your-Folder-Structure)