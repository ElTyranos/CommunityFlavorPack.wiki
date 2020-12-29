# How and when force Steam to reinstall
Steam workshop file management can be stubborn and junky. You may want to force Steam to redownload CFP if...
* The mod is activated but won't start.
* There are missing CFP assets in the barbershop when CFP is the only mod running.

**Option 1:** unsubscribe, launch the game, let the steam workshop update, close the game, resubscribe, reopen the game and let it update again

**Option 2:** go to "_Documents\Paradox Interactive\Crusader Kings III\mod_" and delete all mod files. Then in the game launcher, press "reload all mods"

**Option 3:** go to "_steamapps\workshop\content\1158310\2220098919_" and shigt+delete all content in there. Then unsubscribe and resubscribe.

# Other mods incompatibilities
Several common issues should trigger your "mod incompatibility" warning light
* I see plenty naked characters.
* There are missing CFP assets in the barbershop when you have several mods running.
* Some vanilla or CFP systems are broken.
* The more obvious the issue is, the more likely it's an incompatibility

In that case, try to run Community Flavor Pack only, no other mod, and reproduce your issue before you report.

### But, why ?
Unfortunately, the way the game is coded does not allow to append code (e.g. to change a very specific class or value), you have to overwrite actual game files entirely. If two mods change the same files, they will create incompatibilities. There is nothing that can be done excepted one thing : cooperation and compatibility patches between mods.

### You are a mod author ?
Contact me and I will happily work with you on a compatibility patch. Our mods will work seamlessly in respect of each other intellectual property and the community will benefit greatly from it.
