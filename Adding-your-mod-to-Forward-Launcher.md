After version 1.2, Forward Launcher is planning on starting to accept public mods into the launcher, but how do you do that?

## Step One - Always ask.

I am free on Twitter and other platforms like discord, so you can ask me any time if you want your mod to be included. Just be polite and it should work out :)

## Step Two - Actually add the mod

Now, you have two ways of going about this.

### Option 1 - Easier way
If you're not that much of a technical person, you can always ask me to add the mod for you, and sometimes, this will take less time than if you do it yourself and fuck up, but that's alright! Don't be shy to ask.

Just send me the following information:
```
Your Mods name
Your team's / creator name
A direct download link to your mod's zip
A description for your mod
A background image for your mod
An icon image for your mod
```
And I will return to you soon after!

### Option 2 - Technical, Possibly Faster way

Now, you do need to know how to use JSON and have a basic grasp of Github for this one, but I'll take you through it step by step.

1. Make a Fork of [this repository](https://github.com/ColonelKai/FLauncherData).
2. Start adding your own mod into referencetable.json

First, add your mod's id to the master mod list. Make your mod id something easily typable and all lowercase, no spaces. (Ex. vs Ruria -> vsruria)

Then, go down, add a comma after the last thing (Y'know why if you know how to use JSON lol)

then paste this template and start filling it:
```
"modid":{
	"modName":"Mod Name Here",
	"modDev":"Mod Dev Here",
	"execPath":"execPath Here",
	"modVersion":1,
	"modDescription":"Description bla bla bla bla",
	"bytesToDownload":1,
	"downloadURL":"direct download link here",
	"iconURL":"direct picture link here",
	"bgPictureURL":"direct picture link here"
	}
```

There are some things i need to tell you how to do, and those are:

1. The execPath

The execPath is basically a path that points to your mod's executable.
After unpacking the zip file, where should the launcher look for your executable?

If it is at zip/bob/bob.exe, you set execPath to bob/bob.exe. if it is at zip/bob.exe (right in the zip), you just set it to bob.exe

2. The bytesToDownload.

This one is easy, just download your zip, right-click it, properties, and look at its size in bytes. Make sure you get the top one, NOT the "Size on disk". Paste it, remove the dots and you're good to go.

3. The Download Link.

Make sure, and absolutely make sure that it is a direct download link, it could end with a .zip, or if it's a dropbox link make sure it ends with a dl=1. If it's not a direct download link IT WILL NOT WORK!!!!

Now, all you need to do is to make a pull request back to the main repository, I'll take a look and then accept your request.

That's all!