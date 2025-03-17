# This guide was originally made for the parent project, but as that's no longer maintained, it serves as a tutorial for Companion Display too.
# Getting SP_DC (Deprecated and not a field starting with Companion Display 25.4)
* Open Microsoft Edge and log into Spotify on [Spotify Web Client](https://open.spotify.com/)
* Open edge://settings/cookies/detail?site=spotify.com
* Press the down arrow next to sp_dc
* Copy the text under Content (it should look like a long line of gibberish)
* Paste it onto the SP_DC field as seen in the image below
![image](https://github.com/yagdev/Spotify-Lyrics-For-Discord/assets/53407061/779a1a78-3e47-4d3f-848d-7c6c8836ac61)
* Press the Set button next to the SP_DC field

# Getting Client ID & Client Secret
* Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
* Press "Create App"
* Under "App name" and "App description" you can input whatever you want, under "Redirect URI", input "http://localhost:5543/callback" (without quotation marks)
* Check the checkbox "I understand and agree with Spotify's Developer Terms of Service and Design Guidelines"
* Press "Save"
* Press "Settings"
* Press "View client secret"
* You should now see your Client ID and Client Secret, which you just need to copy and paste onto their respective fields on the app as seen in the image below
![image](https://github.com/yagdev/Spotify-Lyrics-For-Discord/assets/53407061/0faea2b4-59cb-4b99-bc95-ae159181dd13)
* Press the Set button next to those two fields

# Getting Discord Application ID
* Open the [Discord Developer Portal](https://discord.com/developers/applications)
* Press "New Application"
* Give your Application a name and check the "By clicking Create, you agree to the Discord Developer Terms of Service and Developer Policy." checkbox
* Press "Create"
* Press "Copy" under "Application ID"
* Paste it onto the Discord Application ID field on the app as seen in the image below
![image](https://github.com/yagdev/Spotify-Lyrics-For-Discord/assets/53407061/0e2a0401-0313-4a78-be58-9a36147ad112)
* Press the Set button next to the Discord Application ID field