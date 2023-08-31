# Class Mods
Class Mods are an exciting way to add more playstyles to the game. Rather than being limited to the existing classes, you can completely reinvent gameplay.

# Table of Contents
1. [Getting Started](#getting-started)
2. [Class Descriptions](#class-descriptions)
3. [Ability Distribution Presets](#ability-distribution-presets)
4. [Custom Equipment](#custom-equipment)
5. [Passive and Spell Lists](#passive-and-spell-lists)
6. [Progressions](#progressions)
7. [Handling Subclasses](#handling-subclasses)
8. [Localization](#localization)
9. [Custom Icons](#class-icons)
10. [Skill Icons](#skill-icons)

## Getting Started
There's a lot that goes into creating a custom class, but overall it's one of the easier things to do. This guide will go with the assumption that you're building this with the Community Library in mind. If you want to create a class, but don't want to include any parts of it in the community library, this guide will still be applicable, but you may need to make some modifications. You'll also want to skip the rest of this step and head straight to [File Layout](#file-layout).

Building a mod for Community Library involves adding the base components into the Community Library, and building a separate Implementation Mod. To get started, make sure you've followed the steps outlined in our [How to Contribute](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/Making-Contributions) and [Setting up a Development Environment](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/wiki/Setting-up-a-Development-Environment) pages, and have pulled down your own copy of the Community Library.

#### What you need
1. VSCode, or other preferred text editor/IDE
2. Git
3. A local fork of Community Library
4. LSLib
5. Modder's Multitool

Now, before we start, let's just make sure we have the latest code.
1. Open Gitbash in your Community Library folder.
2. Input `get checkout main` to navigate to the main branch.
3. Input `git fetch && git pull` to make sure you have the latest version of the project
4. Finally, Input `git checkout -b BRANCHNAME`, substituting BRANCHNAME with a descriptive name of your branch.

### File Layout
For our Implementation Mod, we'll need to set up a file structure, outside of our Community Library folder. Let's assume something like this, and add and remove as we go:
```
ModName/ (Folder which will contain your mod's folder, zip files, and any other files that won't be converted into a .pak file) 
    ModName/
        /Localization/English/ModName.xml
        /Mod/ModName/meta.lsx
        /Public/ModName/...
```
Of course, sub English with whichever language you want to release your mod in. For the sake of this tutorial, we'll assume English.


## Class Descriptions
We're going to start with the most unintuitively named part of the whole Class workflow. Class Descriptions have nothing to do with Localization - these nodes are, in fact, where we define our Class. This is done in Community Library. Class Descriptions are stored in `Public/ModName/ClassDescriptions/ClassDescriptions.lsx`. The nodes aren't too lengthy, so let's take a quick look at an example provided by MailMe's Death Knight, graciously donated to the Community Library:

```
                <node id="ClassDescription"> 
                    <attribute id="BaseHp" type="int32" value="12"/>
                    <attribute id="CanLearnSpells" type="bool" value="false"/>
                    <attribute id="CharacterCreationPose" type="guid" value="0f07ec6e-4ef0-434e-9a51-1353260ccff8"/> 
                    <attribute id="ClassEquipment" type="FixedString" value="EQP_CC_DeathKnight"/> 
                    <attribute id="Description" type="TranslatedString" handle="h8f688ae8g8104g4542g94cfge4d0b1d5318c" version="1"/> 
                    <attribute id="DisplayName" type="TranslatedString" handle="h0ac042b8g9c9eg40f3g88dag83496ad4b8a8" version="1"/> 
                    <attribute id="HpPerLevel" type="int32" value="7"/> 
                    <attribute id="LearningStrategy" type="uint8" value="1"/>
                    <attribute id="MustPrepareSpells" type="bool" value="false"/> 
                    <attribute id="Name" type="FixedString" value="DeathKnight"/> 
                    <attribute id="PrimaryAbility" type="uint8" value="3"/> 
                    <attribute id="ProgressionTableUUID" type="guid" value="29b323b1-d1fa-4882-a8f3-d4cb0ad6c158"/> 
                    <attribute id="SoundClassType" type="FixedString" value="Fighter"/> 
                    <attribute id="SpellCastingAbility" type="uint8" value="5"/>
                    <attribute id="UUID" type="guid" value="52296c38-fbb5-4e3a-a728-0420884ed152"/> 
                    <children>
                        <node id="Tags">
                            <attribute id="Object" type="guid" value="c7bdcdf2-15e7-456e-adf1-21dda3172e18"/> 
                        </node>
                        <node id="Tags">
                            <attribute id="Object" type="guid" value="1ae7017c-4884-4a43-bc4a-742fa0d201c0"/> 
                        </node>
                    </children>
                </node>
```

### A Closer Look
Looking at the above example, we can see there are a good number of attributes. Let's go over what we're seeing:
- BaseHp - This is the Base HP value of the class(what you'd expect the class to have at level 1).
- CanLearnSpells - This refers to the Wizard's ability to learn spells from scrolls.
- CharacterCreationPose - This references the pose that the class should have during Character Creation. This is typically the same value for all playable classes.
- ClassEquipment - This matches the ID(Name) of an equipment entry, something we'll go over later on in the guide.
- Description - This is the localization handle for our Class' description.
- DisplayName - This is the localization handle for our Class' displayed name.
- HpPerLevel - The base amount of HP gained per level.
- LearningStrategy - Going to level with you, I'm not totally sure what this actually translates to, but the value for most classes is 1. For Archfey Warlock, it's 2.
- MustPrepareSpells - A boolean value on whether or not the class must prepare their spells, if they have any.
- Name - The internal reference to this Class.
- PrimaryAbility - Primary attribute for the class. Maps to the attributes, 1 = STR, 2 = Dexterity, 3 = Constitution, 4 = Intelligence, 5 = Wisdom, 6 = Charisma
- ProgressionTableUUID - Maps to the TableUUID value of the Class' Progressions .
- SoundClassType - Refers to the Sounds this class makes.
- SpellCastingAbility - Similar to `PrimaryAbility`, but identifies the Class' Spellcasting Modifier.

We can also add tags to the class, as you can see.

Once you've finished making your class' ClassDescription node, we'll move on to Ability Distribution.

## Ability Distribution Presets
The Ability Distribution Presets define the presets for a class' Attributes in Character Creation. Overall a fairly simple piece, an `AbilityDistributionPreset` node looks something like this:

```
                <node id="AbilityDistributionPreset">
                    <attribute id="ClassUUID" type="guid" value="52296c38-fbb5-4e3a-a728-0420884ed152"/>
                    <attribute id="Charisma" type="int32" value="8"/>
                    <attribute id="Constitution" type="int32" value="15"/>
                    <attribute id="Dexterity" type="int32" value="8"/>
                    <attribute id="Intelligence" type="int32" value="8"/>
                    <attribute id="Strength" type="int32" value="15"/>
                    <attribute id="Wisdom" type="int32" value="15"/>
                    <attribute id="UUID" type="guid" value="5cd2d546-d19c-4271-9f11-8577b25d51f2"/>
                </node>
```

It's fairly self-descriptive, so I won't break down what each piece means. They key point here is that you need to reference your class, generate an ID for the preset, and assign base stat values for each of the listed attributes.

## Custom Equipment
// TODO

## Passive and Spell Lists
// TODO

## Progressions
// TODO

## Handling Subclasses
// TODO

## Localization
// TODO

## Class Icons
// TODO

## Skill Icons
// TODO