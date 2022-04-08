# **How to get newest game versions**
***
call this url to get newest versions of the AosMulti build, Aos launcher and AttackOnTitanVR:Slavka build
`https://attackonscore.com/aoslauncher/checkversion.php` <br>
Responds is a string formated as a json. In C# use `Newtonsoft.Json` in order to convert string to json object. For the AOS launcher just use the `GetNewestVersion()` function.
***
***
# **How to download files from website**

***
you need to set some options in the url to recive the correct file. Base URL is `https://attackonscore.com/aoslauncher/checkversion.php?platform=` <br> 
**Options you can use:**
* `platform=game-windows` will download newest version of AosMulti for this platform
* `platform=game-linux` will download newest version of AosMulti for this platform !No build for this platform yet!
* `platform=slavka-windows` will download newest version of the Slavka main build for this platform
* `platform=slavka-linux` will download newest version of the Slavka main build for this platform !No build for this platform ever!
* `platform=launcher-windows` will download newest version of the Aos launcher for this platform !No build for this platform yet!
* `platform=launcher-linux` will download newest version of the Aos launcher for this platform !No build for this platform yet!
* `platform=update-windows` !Code not implemented yet!
* `platform=update-linux` !Code not implemented yet! <br>

**If you want to download an update you need to also have these options:**
* !Code not implemented yet!
