RetroPass can't be configured directly from Xbox because it doesn't have a built-in scraper and doing all the configuration presently on Xbox would be fairly tricky. Instead, RetroPass is made compatible with Emulation Station and Launch Box.

# Using Launch Box (Recommended)
LaunchBox is a preferred option because it gives the best results when properly set up. 
**Mainly:**
 - It has support for multiple titles and gameplay screenshots.
 - It supports video media.
 - Set up a specific core for a game, if needed.

## Installing Launch Box
Download & Install [Launch Box](https://www.launchbox-app.com/download) directly to your external storage device (USB Storage) internal storage will **NOT** work.

## Configuring Launch Box Emulators
 * RetroArch
 * [RetriX Gold](/Docs/SetupRetriXGold.md)
 * [Dolphin](/Docs/SetupDolphin.md)
 * [XBSX2](/Docs/SetupXBSX2.md)
 * [Xenia Canary](/Docs/SetupXeniaCanary.md)
3. **IMPORTANT!!!** When you import your content, it will ask you to select which media type to download. If you are using LaunchBox just to configure RetroPass, there is no need to download all the media types because RetroPass needs only a subset. It will speed up your setup process and it will make less burden on the LaunchBox database. You only need to check these media types:
  - "Box - Front" 
  - "Screenshot - Game Title"
  - "Screenshot - Gameplay"
  - "Screenshot - Game Select"
  - "Video"

# Using with Emulation Station
If you do not wish to use LaunchBox, it is also possible to create Emulation Station compatible metadata source.

1. Setup and configure Emulation Station to work with RetroArch on PC, preferably directly on external storage.
2. Download all images, descriptions and videos. There are various scrapers that can download assets from various databases and output to Emulation Station gamelist.xml files
3. Edit **RetroPass.xml** configuration file. 
	
	**\<relativePath>** points to Emulation Station directory on the external storage. Do not put absolute path like "E:\EmulationStation", because when external storage is plugged into Xbox, it might be recognized under a different letter. For example, if EmulationStation folder is in the root of external storage, then it should be configured like this:

	```XML
	<?xml version="1.0"?>
	<dataSource>
		<type>EmulationStation</type>
		<relativePath>./EmulationStation</relativePath>
	</dataSource>
	```
4. Check that **es_systems.cfg** file exists somewhere in the Emulation Station directory and that it has valid systems defined. i.e.
	- Ignore **\<path>** property, it doesn't have to be properly set.
	- Make sure that **\<command>** property for each system is properly configured. Paths are not important, as long as the core name is properly specified. RetroPass ignores everything in the command line except the core name. It knows how to properly pass it to RetroArch.
	- **\<fullname>** is what is actually displayed in RetroPass as the name of the system.
	- In the example below, only relevant properties are shown:

	```XML
	<system>
		<name>nes</name>
		<fullname>Nintendo Entertainment System</fullname>	
		<command>-L %HOME%\\systems\nestopia_libretro.dll</command>
		<platform>nes</platform>
	</system>
	```
5. Setup **gamelist.xml** for every system:
	- **gamelist.xml** must be in its own directory which equals system's **\<name>** defined in **es_systems.cfg**. For example, based on the example in step 3, it is expected that for NES, it should be **/nes/gamelist.xml**.
	- All paths defined in **\<path>**, **\<thumbnail>**, **\<image>**, **\<video>**  must be a relative path to **\<relativePath>** defined in step 3. 
	- For example, if in **Retropass.xml** relative path is 	
	```XML
		<relativePath>./EmulationStation</relativePath>
	```
	- And 
	```XML
		<game>
			<path>./contents/nes/Elite.nes</path>
			<name>Elite</name>
			<desc>The player...</desc>
			<thumbnail>./downloaded_images/nes/covers/Elite-thumb.jpg</thumbnail>
			<image>./downloaded_images/nes/Elite-image.jpg</image>
			<video>./videos/nes/Elite.mp4</video>
			<releasedate>19910101T000000</releasedate>
			<developer>David Braben, Ian Bell</developer>
			<publisher>Imagineer Co., Ltd.</publisher>
			<genre>Action, Shooter</genre>
		</game>
	```
	- Then the thumbnail full path would be
	```
		./EmulationStation/downloaded_images/nes/covers/Elite-thumb.jpg
	```
6. At this point setup is finished. Connect external storage to Xbox and start RetroPass. Follow [First Run and Settings](#first-run-and-settings) section.