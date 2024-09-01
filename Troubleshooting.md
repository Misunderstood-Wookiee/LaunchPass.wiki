
## General Troubleshooting Issues
If after installation and setup you don't see your content:
1. Make sure you have a content library setup on you USB using [LaunchBox](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/wiki/Setup-LaunchBox).
2. Make sure your USB is connected to you Xbox and has all permissions needed [USB Setup Video](https://www.youtube.com/watch?v=peTUb1zbu9A&list=PLGTaokZjTu7hL4PCwaYbNkdLPgQL5NJJ0&index=2&t=1s)
3. Check your LaunchBox content library/data has become corrupt, you can check this by opening LaunchBox on your pc and an error will pop up asking you to restore from a backup if it is damaged in any way.
4. If Platforms/Playlist do not all appear this may be due to having not sorted your platform list in Launch Box by assigning a Sort Order # to each platform in the order wished to display them [Sort Title Video](https://www.youtube.com/watch?v=JHXT0xHFBk0) then delete the LaunchPassUserSettings.xml and LaunchPass.xml from your USB and restart LaunchPass.

## Platform/Playlist Won't Display
_Here are some things to try._

1. Make sure you are indeed displaying the platform/playlist.

2. Adding a _Sort Title: #_. 

3. Try delete the LaunchPassUserSettings.xml and LaunchPass.xml from your USB and restart LaunchPass. 

Edit each your platforms and assign a _Sort Title:_ # (number), the numerical value here will be the order in-which they are displayed.
 
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/a4fd56ff-61a5-4fb1-b61c-35d72fd32906" width="650">
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/e2761218-7298-40ab-9170-39d91ec1b86d" width="650">

### Platform
To do this edit the platform and make sure to include it into a parent.

<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/b38faac9-3a1a-4bba-8428-86951ee446ca" width="500">

### Playlist
To do this edit the playlist and make sure to include it into a parent, and include playlist with platforms is checked.

<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/4b8cbb30-cdd3-427d-b604-cebbd0345854" width="500">
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/7b51ad7c-3c3b-4632-8848-42a75440e690" width="500">

## LaunchPass Hanging at start-up
1. Make sure you have sort order set to all platforms and playlists.
2. Check LaunchBox Data is corrupt. 
3. Try delete the LaunchPassUserSettings.xml and LaunchPass.xml from your USB and restart LaunchPass.

## Thumbnail Caching
- LaunchPass uses its own thumbnail caching system, so it has explicit control over cached thumbnails and used storage. Native Windows thumbnail caching is **not** used.
- Cached thumbnails can be deleted by opening the **Settings** page and clicking the **Delete Cache** button.
- When front box images are to be shown for the first time, they are first cached into a smaller thumbnail for faster loading later. This means when you access platform collections, image loading will be slower until thumbnails are generated.
- A potential crash exists when there are a large number of systems with huge collections above 2000 in any given playlist/platform collection, it is recommended that for collections above 1500, you split them up into playlists with appropriate names _(example: Gameboy 1, Gameboy 2)._ 
_This specifically applies to total titles while displaying the full collection of that platform/playlist._

## Updating & Reinstalling LaunchPass
* It is recommended to uninstall LaunchPass restart your console then reinstall the app or install the update.
* If Updating you must delete your LaunchPassUserSettings.xml and LaunchPass.xml from your USB 
* LaunchPass should always be set as a App not a Game 

## Still need more help

Check out [Basic usage](https://github.com/Misunderstood-Wookiee/LaunchPass/wiki/Basic-Usage),  [Setup LaunchBox](https://github.com/Misunderstood-Wookiee/LaunchPass/wiki/Setup-LaunchBox),  [Video Guides](https://github.com/Misunderstood-Wookiee/LaunchPass/wiki/Video-Guides)  or come join our [Discord](https://discord.gg/f82Tr22vRZ) for help