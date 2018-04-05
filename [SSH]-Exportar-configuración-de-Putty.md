**¿Que se debe hacer para exportar las preferencias del cliente SSH Putty?**

You can export it simply by:

regedit /e "%userprofile%\desktop\putty-sessions.reg" HKEY_CURRENT_USER\Software\SimonTatham\PuTTY\Sessions
Or:
regedit /e "%userprofile%\desktop\putty.reg" HKEY_CURRENT_USER\Software\SimonTatham
For exporting all settings.

Note: do not replace SimonTatham with your username.

regedit /e will simply export all settings to the file putty-sessions.reg (or putty.reg) on Desktop.

***
