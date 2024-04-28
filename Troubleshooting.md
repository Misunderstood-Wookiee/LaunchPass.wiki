`Make sure to turn off logging after troubleshooting, because writing to a log file slows down app performance!`

## General Installation Issues
If after installation and setup you don't see your content:
1. Make sure you have a content library setup using **LaunchBox**.
2. Go to Settings and check **Enable Logging**.
3. Quit LaunchPass and restart it again.
4. Go to Settings and press View (Back) button on the Xbox gamepad.
5. View the log and notice yellow warning and red error log entries.
6. Log file is also generated in the local LaunchPass folder on Xbox.
7. If Platforms will not all appear this may be due to having not sorted your platform list in Launch Box by assigning a Sort # to each platform in the order wished to display them, however, this is not strictly required for normal operation.

## LaunchPass Hanging at start-up
This has been designed to auto-recover from such faults, by generating new XML using the default files + re-adding the default files.
* If you remove Background/font files from USB which are being used by LaunchPass in the current config file the App may still hang on rare occasions you will have to delete the LaunchPass folder from USB to fix it, you can also try re-naming the filenames in the config XML filet to a background/font's that do exist.
* Last resort! delete the LaunchPass folder completely then try-again. (please ensure you keep a backup)

## Thumbnail Caching
- LaunchPass uses its own thumbnail caching system, so it has explicit control over cached thumbnails and used storage. Native Windows thumbnail caching is **not** used.
- Cached thumbnails can be deleted by opening the **Settings** page and clicking the **Delete Cache** button.
- When front box images are to be shown for the first time, they are first cached into a smaller thumbnail for faster loading later. This means when you access platform collections, image loading will be slower until thumbnails are generated.
- A potential crash exists when there are a large number of systems with huge collections above 2000 in any given playlist/platform collection, it is recommended that for collections above 1500, you split them up into playlists with appropriate names _(example: Gameboy 1, Gameboy 2)._ 
_This specifically applies to total titles while displaying the full collection of that platform/playlist._

## Platform/Playlist Won't Display
_Here are some things to try._
* Adding a _Sort Title: #_. 

Edit each your platforms and assign a _Sort Title:_ # (number), the numerical value here will be the order in-which they are displayed. 
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/a4fd56ff-61a5-4fb1-b61c-35d72fd32906" width="650">
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/e2761218-7298-40ab-9170-39d91ec1b86d" width="650">


* Make sure you are indeed displaying the platform/playlist.


### Platform
To do this edit the platform or playlist and make sure to include it into a parent.

<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/b38faac9-3a1a-4bba-8428-86951ee446ca" width="500">

### Playlist
To do this edit the platform or playlist and make sure to include it into a parent, and include playlist with platforms is checked.

<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/4b8cbb30-cdd3-427d-b604-cebbd0345854" width="500">
<img src="https://github.com/Misunderstood-Wookiee/LaunchPass/assets/22002023/7b51ad7c-3c3b-4632-8848-42a75440e690" width="500">

