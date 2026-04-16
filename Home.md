# Manialink SideQuests  
_While it was named with TM2 in the title to reference TrackMania², `Wawawawu!` came to me with ShootMania in mind and it **works in ShootMania**! You just need to add `&SM=1` in the Manialink calls._  

For help on how to use this tool, please refer to the readme.

## Side note regarding TM 2020
For security reasons, HTTP requests were disabled in TM2020 ManiaScript, which is the language used in the Manialink. Requests would always be required to keep track of players finishing the quests, so this project will not be usable in this game, until an eventual new update there. In the ManiaScript reference, the methods are still visible, so it'd require some testing to verify if they're disabled from elsewhere or if it works fine.  

~~Apparently Manialinks are usable too in the new TrackMania, without the need to create one anywhere on their end. You'll just use the direct URL of your script(s) instead of a internal "code" like `MLSideQuests` or `nickedit` can be in previous Maniaplanet titles.
Sadly, they changed a decent part of the structure and you'll need to adjust the current ManiaScript inside Main.php. Feel free to fork the current project.~~
