# Adding Subclass Compatibility

## Getting Started

BG3 Community Library's Subclass Compatibility Framework makes it easy to make your Subclass compatible with other Subclass mods. You only need to add a small amount of code to three files: 

1. `CommunityLibrary/Public/CommunityLibrary/Progressions/Progressions.lsx`
2. `CommunityLibraryDummies/Public/CommunityLibraryDummies/ClassDefinitions/ClassDefinitions.lsx`
3. `CommunityLibraryDummies/Localization/LANGUAGE/CL_Dummy_Locals.xml`

Before we jump into the guide, here's [a clean example PR](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/pull/39/files) of what these additions will look like.

#### Setting up a branch
- Be sure to set up a branch for this, with a descriptive name:
`git checkout -b "my-subclass-support"`, replacing `my-subclass-support` with the descriptive branch name

Now you're ready to get cooking!

## Progressions
In `Progressions.lsx`, underneath the Integrated Race progressions, you'll find a progression for each class, at the level at which they gain subclasses. All that you need to do here is add your Subclass's Subclass node in your subclass' class progression. At the time of writing, the Monk progression makes for a good example, and looks like this:

```xml
        <node id="Progression">
          <attribute id="Boosts" type="LSString" value="ActionResource(KiPoint,1,0);ActionResource(DeflectMissiles_Charge,1,0)"/>
          <attribute id="Level" type="uint8" value="3"/>
          <attribute id="Name" type="LSString" value="Monk"/>
          <attribute id="PassivesAdded" type="LSString" value="DeflectMissiles"/>
          <attribute id="ProgressionType" type="uint8" value="0"/>
          <attribute id="TableUUID" type="guid" value="fe1319a2-86be-469c-aab5-e3b0bd714e0e"/>
          <attribute id="UUID" type="guid" value="296468cb-3640-4460-9f44-b30ee820a9ed"/>
          <children>
            <node id="SubClasses">
                <children>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="22894c32-54cf-49ea-b366-44bfcf01bb2a"/>
                  </node>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="2a5e3097-384c-4d29-8d6e-054fdfd26b80"/>
                  </node>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="bf46d73f-d406-4cb8-9a1d-e6e758ca02c7"/>
                  </node>
                  <!-- Place Mod-added Subclass Nodes here --> 
                  <node id="SubClass"> <!-- Kensei by YuukaYunna -->
                    <attribute id="Object" type="guid" value="dd9f59af-7b14-4d01-bb7a-cbb372ff0a7a"/>
                  </node>
                  <node id="SubClass"> <!-- Sun Soul by Kingdomyoshi -->
                    <attribute id="Object" type="guid" value="62db00d9-2298-43a3-9fd8-64cdfed3a0df"/>
                  </node>
                </children>
              </node>
          </children>
        </node>
```

Below the Comment declaring to Place mod-added subclass nodes beneath, we have two nodes, one for the Kensei Monk, the other for the Way of the Sun Soul. You'll also notice that commented beside the subclass node is the Class' name and author. These help both for organization and readability, as well as a quick and easy way to know who made which subclass.

#### Testing
Now, you can test this already - package your local branch of the Community Library, no need to do anything with the dummies module just yet. Make sure you have a load order like the following:

```
- ImprovedUI (optional, recommended)
- CommunityLibraryDummies
- Any Subclass Mods you want to test with
- Your Subclass Mod
- Community Library
- Other mods
``` 

When you load in, go to Character Creation if your subclass selection is at level 1, or play your way (unless you have a handy save ready for level-up) to the level needed to test your class. Once you reach the subclass choice level, you should see your subclass showing up as an option, alongside any other subclasses you test it with.

But that's the happy path. Try this again, but without your mod loaded - after all, most players will only want a few different options. When you reach the UI with the Subclass selection pane, the game will crash without warning. This is because the progression is trying to access a Class' ID that doesn't exist. That's where our CommunityLibraryDummies module comes in.

## ClassDefinitions
In CommunityLibraryDummies, we need a few things: A dummied version ClassDefinition Entry, and Localization strings for it.

//TODO

## Localization
//TODO