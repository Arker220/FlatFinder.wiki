This guide is for Arch users ONLY.
Could be possible on other distros, but NO testing has been done on those. Proceed with caution, non Arch users!
This part will have you compile the files for the AppImage yourself. 
First, download the source code by going to the Home page of this wiki and clicking "Installing from source? Click me!".
Then, install [appimagetool.](https://appimage.github.io/appimagetool/)
Once that's done, go to your Terminal and do "cd Downloads" or wherever you installed the source code.
***REMEMBER TO RENAME YOUR FOLDER WITH THE DESKTOP FILE TO END IN .AppDir! THIS IS ABSOLUTELY NECESSARY!***
Then do "ARCH=x86_64 appimagetool whateveryounamedthe.AppDir". Replace "whateveryounamedthe" to what you named your .AppDir folder.
You should now have a newly compiled AppImage, ready to go!