LaunchPass can't be configured directly from Xbox because it doesn't have a built-in scraper and doing all the configuration presently on Xbox would be fairly tricky. Instead, LaunchPass setup is done with [LaunchBox](https://www.launchbox-app.com) on a PC/Laptop the metadata collected is then used in LaunchPass.

# About

**Mainly:**
 - It has support for multiple titles and gameplay screenshots.
 - It supports video media.
 - It can sort your game titles & platforms
 - Scrape box art & screenshots
 - Manage the info about your games to be displayed.
 - Set up a specific core for a game, if needed.

## Installing Launch Box
Download & Install [Launch Box](https://www.launchbox-app.com/download) directly to your external storage device intended to be used on the Xbox (USB Storage) internal storage **DOESN'T** work. 

***

## How to Configure/Add Emulators
![lbaeg01](https://user-images.githubusercontent.com/22002023/219881715-4a4911c3-2d19-4385-8377-a169233b5736.png)
![lbaeg02](https://user-images.githubusercontent.com/22002023/219881684-22ab167c-5fcf-4fec-b089-aaeaee8e2c5f.png)

**Example Setup**

![Example Emulator Setup](https://github.com/Misunderstood-Wookiee/LaunchPass/blob/bc6183fd35410ff5e0602af02426a67f8434f150/Docs/Setup_Images/lbaeg03..png)

***

 ### RetroArch
1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. Don't worry about the Application Path parameter. It's enough to just input `retroarch`

![Retroaarch Emulator ](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_retroarch_edit_emulator.png)

![RetroArch associated Platforms](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_retroarch_associated_platforms.png)

***

 ### RetriX Gold
 1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. Don't worry about the Application Path parameter. It's enough to just input `RetriX.UWP.exe`

![setup_retrixgold_edit_emulator](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_retrixgold_edit_emulator.png)

 
 4. Click **Associated Platforms**, and make sure "Default Emulator" checkbox is checked for platforms that should be started with RetriX. If "Default Emulator" is not checked, then RetroArch is used instead.

![setup_retrixgold_associated_platforms](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_retrixgold_associated_platforms.png)

***

 ### Dolphin
 1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. The application Path doesn't have to point to a real application. It's enough to just input something like:
 * `dolphin.exe`
 * `/random_path/dolphin.exe`
 * `dolphin`

![setup_dolphin_edit_emulator](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_dolphin_edit_emulator.png)

 
 4. Click **Associated Platforms**, and make sure "Default Emulator" checkbox is checked for platforms that should be started with Dolphin. If "Default Emulator" is not checked, then RetroArch is used instead.

![setup_retrixgold_associated_platforms](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_dolphin_associated_platforms.png)

***

 ### XBSX2
 1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. The application Path doesn't have to point to a real application. It's enough to just input something like:
 * `xbsx2.exe`
 * `/random_path/xbsx2.exe`
 * `xbsx2`

![setup_xbsx2_edit_emulator](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_xbsx2_edit_emulator.png)

 
 4. Click **Associated Platforms**, and make sure "Default Emulator" checkbox is checked for platforms that should be started with XBSX2. If "Default Emulator" is not checked, then RetroArch is used instead.

![setup_xbsx2_associated_platforms](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/a275685d553ffe6496cf2fd595fa592ce5ea86b2/Docs/Setup_Images/setup_xbsx2_associated_platforms.png)

***

 ### Xenia Canary
 1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. The application Path doesn't have to point to a real application. It's enough to just input:
 * `xenia-canary.exe`
 * `/random_path/xenia-canary.exe`
 * `xeniacanary.exe`
 * `/random_path/xeniacanary.exe`
 * `xenia-canary`
 * `xeniacanary`

![setup_xeniacanary_edit_emulator](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/692bd885b0adddf374d6756724edb0fcb13cc703/Docs/Setup_Images/setup_xeniacanary_edit_emulator.png)

 
 4. Click **Associated Platforms**, and make sure "Default Emulator" checkbox is checked for platforms that should be started with Xenia Canary. If "Default Emulator" is not checked, then RetroArch is used instead.

![setup_xeniacanary_associated_platforms](https://github.com/Misunderstood-Wookiee/RetroPassUltimate/blob/692bd885b0adddf374d6756724edb0fcb13cc703/Docs/Setup_Images/setup_xeniacanary_associated_platforms.png)

***

### PPSSPP
 1. Open LaunchBox
 2. Go to **Tools -> Manage... -> Emulators**
 3. Click **Add** to add an emulator. The application Path doesn't have to point to a real application. It's enough to just input:
 * `ppsspp.exe`

![setup_ppsspp_edit_emulator](https://github.com/Misunderstood-Wookiee/LaunchPass/blob/bc6183fd35410ff5e0602af02426a67f8434f150/Docs/Setup_Images/setup_ppsspp_edit_emulator.jpg)

 
 4. Click **Associated Platforms**, and make sure "Default Emulator" checkbox is checked for platforms that should be started with PPSSPP. If "Default Emulator" is not checked, then RetroArch is used instead.

![setup_ppsspp_associated_platforms](https://github.com/Misunderstood-Wookiee/LaunchPass/blob/bc6183fd35410ff5e0602af02426a67f8434f150/Docs/Setup_Images/setup_ppsspp_associated_platforms.jpg)

***

## Supported Media Types
 **IMPORTANT!!!** When you import your content, it will ask you to select which media type to download. If you are using LaunchBox just to configure LaunchPass, there is no need to download all the media types because LaunchPass needs only a subset. It will speed up your setup process and it will make less burden on the LaunchBox database. You only need to check these media types:
  - "Box - Front"  - _Used with Box-2D Type_
  - "Box - 3D"     - _Used with Box-3D Type_
  - "Cart - Front" - _Used with Cart-Front Type_
  - "Disc"         - _Used with Cart-Front Type_
  - "Clear Logo"   - _Used with Clear Logo Type_
  - "Fanart - Background" - _Used with Fanart-Background Type_
  - "Screenshot - Game Title"
  - "Screenshot - Gameplay"
  - "Screenshot - Game Select"
  - "Video" - _Used for displaying video in Game Details_

**Example**

![media_types](https://github.com/Misunderstood-Wookiee/LaunchPass/blob/059addbc6893c93cc3d186174f98e54299ae06b2/Docs/Setup_Images/media_types.png)

***

## Video Guides
* [Compliation Playlist of Launch Box Guides](https://www.youtube.com/playlist?list=PLdwb2Px8fsAAFMVIDCOLc1xr6Dzwqh4Xg)
* [How to Change Platform Images (UI Method)](https://youtu.be/CcuDPGksGy4)
* [How to Change Platform Images (File Browser Method)](https://youtu.be/T0Ida9ibgaI)
* [How to Sort Platforms using Sort ID](https://youtu.be/JHXT0xHFBk0)
