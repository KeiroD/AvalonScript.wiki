# Introduction

`Voodoo²` was created implicitly for use with `mIRC` 7.x. (We personally were running `mIRC` v7.45 during the development of this script.) It's entirely possible that `Voodoo²` will work with older versions of `mIRC`, but we cannot guarantee that it will. I will not offer support for older versions. It's recommended that you update your copy of `mIRC`.

All of this can be accessed via right click inside `mIRC`. If you somehow manage to mess up the settings, it's a relatively simple matter to recover from that by coming back here and copying the necessary scripts to return `mIRC` to a usable state.

# Available Commands

`/ooc` - Prints comments in OOC brackets set by the profile.
 - Syntax: `/ooc <text>`

`/describe` - Posts the text in your character's description box to the active channel or query.
 - Syntax: `/describe`

`/sayinfo` - Posts the text in your character's info box to the active channel or query.
 - Syntax: `/sayinfo`

`/sendpic` - Sends your character's profile picture to the specified user.
 - Syntax: `/sendpic <name>`

`/note` - Opens your characters scratch pad for notes.
 - Syntax: `/note [profile]`

`/aschar` - Sends a single post with the specified profile settings.
 - Syntax: `/aschar <profile name> : <text>`

`/char` - Switches character profiles.
 - Syntax: `/char <profile name>`

_Note that the NPC commands below require that the channel mode, `+N` be enabled for this to work. e.g., if you want to utilize NPC commands in `#examplechannel`, you'd need to do `/mode #examplechannel +N`_

_Note 2: If you attempt to utilize the `/scene` command in any other client, including the default `mIRC` client, you will need to modify the command to the following: `/scene #channel : <text>` in order for it to show up properly._ 

`/npcsay` - Utilizes DarkMyst's /npc command in the active channel, and cuts text accordingly. Carries colors over from the active profile in the channel.
 - Syntax: `/npcsay #channel <npc name> : <text>`

`/npcact` - Utilizes DarkMyst's /npca command in the active channel, and cuts text accordingly. This is like the default /me command and uses the action color. Carries over colors from the active profile in the channel.
 - Syntax: `/npcact #channel <npc name> : <action>`

`/npcscene` - Utilizes DarkMyst's /scene command in the active channel.
 - Syntax: `/npcscene <scene>`

## The Grimoire

The `Grimoire` is a `Voodoo²` utility that allows you, the roleplayer, to store multiple profiles along with their respective text settings when playing. The tabs are fairly self-explanatory, so I will not add descriptions for what those tabs do and how to use them.

Below is a first-start screenshot of the `Grimoire`:<br>
![Screenshot of the Grimoire](http://i.imgur.com/QL3a6Uo.png)<br><br>

The `~` icon in the left corner allows you to copy an existing profile to a new profile. It will ask you for a name for the new profile. Great for when you want to just copy the text formatting but change details of the character in question.

The `+` icon to the right of the `~` icon allows you to create a new profile for a character you want to create.

The `-` icon to the right of the `+` icon allows you to delete a profile for a character that you no longer want.

## Fatmouth v2

`Fatmouth v2` is a `.NET` application, designed to work around the limitations of `mIRC`'s character limit. Roughly `4,000` characters is the limit, if I recall correctly. This utility allows you to post *extremely* long posts, well above roughly `12-30` paragraph posts. It is accessible outside of `mIRC` and is not meant to be loaded inside `mIRC`. Attempts to do this will likely cause issues.

Run `Fatmouth v2` from wherever your `AvalonScript` lives and you should be able to post huge posts to IRC. :)

![Screenshot of Fatmouth v2](http://i.imgur.com/7KWzIwX.png)

## Other Features of Voodoo²

More to be added.