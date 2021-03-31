A map template is available for download [here](https://mega.nz/folder/m8IiiBRJ#y6RGS4ppXMuo1fi5Z2yjLw). This template comes with a Launcher project that will compile your map, a Source project that you can add your map code to, and a default WarCraft III map file containing only the dummy unit type that is required by [[WCSharp.Dummies|WCSharp.Dummies]].

Before launching the project, ensure that the Warcraft III executable path is correctly defined in `Launcher/app.config`. Aside from that, this map template should work out-of-the-box. All you need to do after opening it up in Visual Studio is right click on the "Launcher" project, select "Set as Startup Project", and execute the project (F5).

Here are a number of other useful features contained in the map template:
* The Source project contains imports for War3Api and all WCSharp packages. The Launcher project contains an import for [[WCSharp.ConstantGenerator|WCSharp.ConstantGenerator]].
* A .gitignore file for source control.
* The Launcher project contains an app.config file which contains a "wc3exe" key that you should configure to lead to your Warcraft III executable. The .gitignore file is set to ignore this file, allowing every person working on your map to define their own app.config file and set their own executable location.
* The Source project contains a reference to war3map.lua in case you want to inspect the transpiled code.
* Upon starting the Launcher, you'll be provided with a few options. One of these is to generate constants. This is done via the [[WCSharp.ConstantGenerator|WCSharp.ConstantGenerator]] package. Choosing this option will cause it to read a number of files and generate appropriate constant files. Follow the link for more details.

Lastly, before using the WCSharp template, I always recommend checking for updates, as the package references in the template are not guaranteed to be the most up to date. To do so, right click on either the "Launcher" or "Source" project and select "Manage NuGet Packages", then select "Updates" and you will find an overview of packages for which there are updates available.