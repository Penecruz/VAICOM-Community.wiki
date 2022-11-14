This short how-to will eyplain how to enable the VisualStudio Debugger for VAICOM .dll in VoiceAttack

1. Start Visual Studio as Administrator if your Windows has UAC enabled.
2. (Optional) Set the Project builds to your Voice Attack folder. Therefore right click the projects and select "Properties". On The Build tab change "Output path" to "<Your Voiceattack Installfolder>\Apps\VAICOM" for VAICOM and VAICOM_APP project and to "<Your Voiceattack Installfolder>\Apps\VAICOM\Extensions" for RIO and ThemePack projects. This step is optional, if you do not do that, you can copy ddl and pdb files there manually.
3. For the VAICOM Project, open project properties page on the "Build Events" Tab and remove the Post-Build events that remove pdb-Files and config files.
4. For each project in the properties Dialog on the "Build" tab make sure you click advanced and set "Debugging Information" to "Full" 
5. In the top menu click  Debug->Options. The Debugging->General options tab should open. Untick "Enable Just My Code" option.
6. Build the solution.
7. Start Voice Attack.
8. In VS select "Debug" from the top menu and select "Attach to Process". Select Voiceattack.exe from the List of available processes and click attach.
9. Use the Debugger to set breakpoints and other stuff.


