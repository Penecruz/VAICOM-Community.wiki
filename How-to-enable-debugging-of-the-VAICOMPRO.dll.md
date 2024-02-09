To enable the VisualStudio Debugger for VAICOM .dll in VoiceAttack, you must have VoiceAttack running as VAICOMPRO is just a plugin.

* Start Visual Studio as Administrator if your Windows has UAC enabled.
* (Optional) Set the Project builds to your Voice Attack folder. Therefore right click the projects and select "Properties". On The Build tab change "Output path" to "\Apps\VAICOM" for VAICOM and VAICOM_APP project and to "\Apps\VAICOM\Extensions" for RIO and ThemePack projects. This step is optional, if you do not do that, you can copy ddl and pdb files there manually.
* For the VAICOM Project, open project properties page on the "Build Events" Tab and remove the Post-Build events that remove pdb-Files and config files.
* For each project in the properties Dialog on the "Build" tab make sure you click advanced and set "Debugging Information" to "Full"
* In the top menu click Debug->Options. The Debugging->General options tab should open. Untick "Enable Just My Code" option.
* Build the solution.
* Start Voice Attack.
* In VS select "Debug" from the top menu and select "Attach to Process". Select Voiceattack.exe from the List of available processes and click attach.
* Use the Debugger to set breakpoints and monitor the interaction of the VAICOMPRO.dll with VoicAttack.