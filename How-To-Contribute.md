Under Construction...

# Building Instructions
Note: Everything should be built for 32 bit.

## Downloading PIP 
1. https://pip.pypa.io/en/latest/installing.html ## this is a package installer

If you are on windows, skip this if you are on mac.
2. you will also need to install pip for windows extension ## need to get the link

## Python build instructions 2.7

1. pip install bottle # bottle is the webserver
2. pip install cherry # cherrypy is the muti threaded add on for bottle
3. pip install numpy # this is used to calculate the automatic align to center...

If you are on windows, skip this if you are on mac.
4. win32 ui, it can be found at http://sourceforge.net/projects/pywin32/.  This is used to see if meshmixer is actually open.


## Building into executable 
1. pip install pyinstaller
2. pyinstaller build.spec
3. You will need to copy over the extensions folder to {$projectfolder}/dist/extensions, this wasn't packaged in because the packager was trying to link dependencies of the code in this file, which is injected runtime in our case.  Also, the additional .exe at  {$projectfolder}/dist is just a dummy .exe, still haven't figured out how to get rid of it.