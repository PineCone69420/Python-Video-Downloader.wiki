# Introduction
On January 23, 2024, Mozilla introduced Firefox version 122.

This version introduced many features and fixes, however it broke the ability to bake cookies in PVD.

The issue is found in the name of the "Personal" container. Specifically, instead of showing:

> userContextPersonal.label

It now shows:

> user-context-personal

Thus the script throws an UnboundLocalError when attempting to access containers.json.

Despite updating the code to account for this, yt-dlp throws an UnboundLocalError and claims `user-context-personal` cannot be found in containers.json. So we must change the name to `Personal` using the following steps:

# Solution

In order to fix this bug, you will need to perform the following steps:

NOTE: Ensure you are running Firefox v.122 or higher! If you are not, you can continue to use 1.04a.
You can check your version by clicking the hamburger menu (3 horizontal lines) on the top right under the X button, then click `Help` and `About Firefox`

1. Download version 1.04b of PVD found [here](https://github.com/jose011974/Python-Video-Downloader/releases).

2. Delete version 1.04a and replace it with 1.04b

3. Update the Firefox Multi-Account Extension (it should update automatically)

4. Click the Puzzle piece and find the "Firefox Multi-Account Containers" extension. Click on it.

5. It should pop up a little menu. The first time you open the Containers, a setup like menu will appear. Just click next and when prompted about syncing or using the Mozilla VPN, click "Not Now"

6. You should see a menu like this when the setup is complete:

    ![enter image description here](https://i.postimg.cc/FR6tsBs8/Containers-Menu.png)

7. Click on `Manage Containers`, then click on the `Personal` container
8. Change the color and icon, then click the left facing arrow twice on the top left. It looks like this: `<`
9. You should be back at the menu on step 6. If not, just click away from the menu and open the Containers extension again by following step 4.
10. Click on the Personal container from the list, then close and open Firefox. 
11. Type `about:profiles` into the Address Bar or click [here](about:profiles)
12. Find the active profile and find "Root Directory" in the left hand side. Then click `Open Folder`.
13. In the profile folder, find `containers.json` and open it with your text editor of choice
14. You should see something like this:


	  `{"version":5,"lastUserContextId":5,"identities":[{"icon":"fingerprint","color":"blue","public":true,"userContextId":1,"name":"Personal"}...`

	NOTE: You may need to "prettyify" the code in order to make it readable. You can use [jsonformatter.org](https://jsonformatter.org/json-pretty-print) or DuckDuckGo's built in json formatter. Just type "json formatter" into DuckDuckGo.

15. You should be able to find `name:"Personal"` in containers.json.


	NOTE: If you instead see `...name:user-context-personal...` then you need to close Firefox completely, meaning no windows / tabs should be open. If you still see `user-context-personal`, restart your computer.

	In addition, if you see `..."version":4...` vs `..."version":5...` then you need to update Firefox and the Containers extension. Close all Firefox windows / tabs and open Firefox or restart your computer.

16.  Assuming you see `Personal` next to `name` in containers.json, you may open Firefox and begin to log into your websites that require cookies by:
17. Right click a tab, then click `Open in New Container Tab` and select `Personal`
18. ???
19. Profit!

As always, if you have any issues please report them [here](https://github.com/jose011974/Python-Video-Downloader/issues).
