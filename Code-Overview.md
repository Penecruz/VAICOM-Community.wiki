### The Projects ###

The VaicomPro solution consists five projects VAICOM, RIO, ThemePack, VAICOM_App and VAICOM_Installer. Versioning across all projects is managed by Directory.Buil.Targets.cs that sits in the main solution. When the soulution is built, ThemePack and RIO are embedded in the main VAICOMPRO.dll. Even though we still call them extensions they are now included as a single .dll aput controlled from the Extension tab of the VaicompPro UI.

VaicomPro interacts with DCS by appending DCS .lua files in the main DCS World installation and installs as a "module" in the Users Saved Games/DCS World folder.

**VAICOM**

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
* Resources - Contains all the .wav files that are randomized. you can add to these put they will require defining by the .resx process to be usable.


