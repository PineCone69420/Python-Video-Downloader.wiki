# This is no longer a valid way to pass cookies for version 1.04b or higher of PYD!

# Versions 1.04a or lower can use this guide.

_**This is a quick and dirty guide. I will eventually format this to a proper guide. If you have any problems, make an issue.**_

**Since I have "_Small Brain_", PVD requires a profile folder to work at all. In the future, I will make this requirement optional.**

If PVD brought you to this page, it is because you do not have your cookies set up properly, and a video you tried to download requires you to be logged in. This can happen with Twitter, as you need to be logged in to see tweets, including NSFW tweets.

Right now, I only have Firefox support implemented. I have _**no plans**_ to implement Chromium browser support at this time. (however, it shouldn't be impossible.)

### Current Method:

Versions 1.04 and above use cookies.txt to pass cookies to PVD.

If a cookies.txt is not found, it will be created when you run the script.

The syntax is as follows (the layout is broken, but you get the idea. thanks GitHub.):

_# cookies.txt for Python Video Downloader by PineCone_

_# Instructions: Replace 'PROFILE NAME GOES HERE' with the name of the folder that corresponds to your Firefox profile._
_# If you don't know what any of this means, please go to https://github.com/jose011974/Python-Video-Downloader/wiki/How-to-add-your-cookies-to-Python-Video-Downloader_
 
_# Windows:_
PROFILE NAME GOES HERE (this is where you put your profile folder name if you are on Microsoft Windows 10/11)
 
_# Linux:_
PROFILE NAME GOES HERE (this is where you put your profile folder name if you are on Linux)

Once that is complete, you must download the Firefox Containers Extension.

1. Click [here](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) to download the Firefox Containers Extension (required to allow access to cookies; I am not sure if yt-dlp is purposely not looking in the right spot, but when I tried without the extension it always complained that it found 0 cookies. This was fixed with the containers extension.)

2. Open your website of choice and right-click the tab and hover over "Open in New Container Tab", then click "Personal". It should open the tab with a blue line on the top of the tab.

3. Log into your website of choice.

4. ???

5. Profit!

You WILL have to open the tab in the Personal container every few days to refresh the login token. Otherwise, you will be logged out and have to repeat steps 1-5 again.

### OLD METHOD (Applies to any version below 1.04)

### Firefox:

1. Go to %appdata%\Mozilla\Firefox\Profiles

2. Find the folder that is associated with your session. I use the "Date Modified" column to find the most recent access date.

3. Copy the name of the folder

4. Use Notepad or your favorite text editor of choice to open "Python Video Downloader - yt-dlp - v1.02.py"

5. Scroll down to line 1146 or near the very bottom till you see the following:

`cookie = ('firefox', 'PASTE PROFILE FOLDER NAME HERE', None, 'userContextPersonal.label')`

* Replace "PASTE PROFILE FOLDER NAME HERE" with the name of the folder you copied earlier. It should look like this: 07oa3ig4.default-release

Now you should see this: `cookie = ('firefox', '07oa3ig4.default-release', None, 'userContextPersonal.label')`

6. Click [here](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) to download the Firefox Containers Extension (required to allow access to cookies; I am not sure if yt-dlp is purposely not looking in the right spot, but when I tried without the extension it always complained that it found 0 cookies. This was fixed with the containers extension.)

7. Open your website of choice and right-click the tab and hover over "Open in New Container Tab", then click "Personal". It should open the tab with a blue line on the top of the tab.
[cookies.txt](https://github.com/jose011974/Python-Video-Downloader/files/13038741/cookies.txt)


8. Log into your website of choice.

9. ???

10. Profit!

You WILL have to open the tab in the Personal container every few days to refresh the login token. Otherwise, you will be logged out and have to repeat steps 7-10 again.
