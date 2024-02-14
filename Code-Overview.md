### The Projects ###

The VaicomPro solution consists five projects VAICOM, RIO, ThemePack, VAICOM_App and VAICOM_Installer. Versioning across all projects is managed by Directory.Buil.Targets.cs that sits in the main solution. When the soulution is built, ThemePack and RIO are embedded in the main VAICOMPRO.dll. Even though we still call them extensions they are now included as a single .dll aput controlled from the Extension tab of the VaicompPro UI.

VaicomPro interacts with DCS by appending DCS .lua files in the main DCS World installation and installs as a "module" in the Users Saved Games/DCS World folder.

##VAICOM##

VAICOM the main project contains six main sections.
* The UI - Is the graphical interface that allows configuration of VaicomPro Preferences and other options. It is coded via a ConfigWindow.xaml file that allows graphical based copy and paste, drag and drop coding in Visual Studio. Each tab has an conected GUI.page with the underling code to execute the selections. Resources, images etc are contained in the Resources folder of the project.
* Settings - This consists of the projects over arching config and static conditions. Many fuctions refer back to these files for their initial configuration when the .dll is installed. A seperate state.cs file is kept in the project to manage may aspects. there are many switches in state to control aspects of the build (release vs Beta, deep debbug etc)
* Server - This is the hub of the plugin, it gathers much of the information needed from DCS when it first connects. Examples are what module has loaded in what is the terrain, Mission and airport the player is at. It also manages the disconnect to. Server applies equally to single player and multiplayer enviroments. Consider it the VaicomPro server that connects DCS to the VAICOMPRO.dll.
* Resources - Basically a repositoy for all the files the project uses, This includes the graphics, audio files, fonts etc for the UI. Importantly it hold the appended versions of the .lua files that are added to DCS. and a copy of the origional ones when it switches extension on and off. Changes in DCS side lua during updates need to be refected in these files.
* Database - This is where additionas to modules, ATC recipients, terrains and commands must be added and updated. It consusts of an Aliases file that is a spoken word register, Labels what they are refferd to as in the log of Voice Attack output and Records the main datbase of actual DCs side strings linked to Vaicom Commands.
* Client - This is where message handling and construction takes place to generate the command set to be passed to the server and onto DCS to execute the command. Firstly it initializes then call handling deternmis the radio in use and then message construction checkes if a recipient is available and passes the message. All of these are taken from the database.

**RIO**

The AIRIO Extension or Jester Control for the F-14 module by Heatblur
* This interacts with DCS slightly differently to the main VAICOM project, it uses a command map that uses device macros that intetract direclty with the Jester Wheel at a device level rather than calling the wheel itself each macro is defined in the Sequences.cs file then appended to a device in the Atom.cs file. It uses it's own Aliases and labels and has it's own resorce folder for Jester audio.
* Message handling is still controlled via the VAICOM Client and any changes to log output must be defined there.
* RIO is now embedded in the main VAICOMPRO.dll when it is built so the project does not require to be built or exported with the installer.

**ThemePack**

The Chatter extension for adding random real life audio while you are flying. It has themes based on the type of operation you are simulating.
* Resources - Contains all the .wav files that are randomized. you can add to these, however they will require defining by the .resx the resx generated file. To do this you must run resgen.exe and not manually edit the resx file. rebuilding the project will achive the same outcome.
* Audio Files - must be wav format and saved with an 8000Hz sample rate and 16 bit Mono PCM format. This keeps file sizes low and reduces latency. Volume will need to be matched with existing files to ensure a consistant volme in the theme and across the entire chatter extension.
* Themes - Are defined by individual resx files and can be added to the chatter.cs file.
* Auto Selection - is defined in the DCSModules.cs file located in the VAICOM project. It must match the string defined in the resx file name.
* ThemePack (Chatter) is now embedded in the main VAICOMPRO.dll when it is built so the project does not require to be built or exported with the installer.

**Vaicom App**

The Vaicom_App is a simple heartbeat monitor that will relaunch Voice Attack should it crash or be shutdown. It auto minimises to the system tray and requires manual exiting one it is running.
* Monitoring is sent and recieved via UDP, you will see the BCN flashing in the VaicomPro UI PTT page indicating that the hearbeat is running.
* Any hung condition of Voice Attack will cause the Vaicom App to kickstart Voice Attack also.

**VAICOM Installer**
This project uses Microsoft Visual Installer Projects 2022 as an Extension to package up the consolidated VAICOMPRO.dll (with embedded AIRO.dll and Chatter.dll).
* Resources - Contain the installer resources includeing a docx version of the vaicomPro Community Manual and PDF versions. The installer will package the PDF version.
* Auto Updater - Is managed via three files that reside in the installers resources folder VAICOMPRO.zip, Betaupdates.json and updates.json. The zip is only used to load Beta versions of the VaicomPro.dll and Viacompro.exe (app) and is called by the Betaupdates.json. The json must indicate a newer version to trigger the update routine. Updates.json points to the latest GitHub release (zip folder). You must edit this for each release version one the release has been published on GitHub.




