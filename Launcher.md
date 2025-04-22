# The Launcher
For this app, we created a dedicated launcher because we didn't want to let our users downloading the .zip file every time; so we made a system that can update the app whenever we release a new version, open the app with just one click, store the app in a selected location and let you use it without worries.

### How can i get the launcher?
Very easy, we created an [installer](https://github.com/TheComet10/RAS/releases/tag/Installer) to let you do so!

## How the launcher works
We have used a .NET application to do so. We have stored online the .zip file, the launcher downloads it, unzips it and it's all done. The first time it opens, it will download directly the app in the folder selected by the installer, but when it comes to update, it will asks you if you want to. Don't worry, the app can be used even if it's not updated. Inside the installer you can find the current version of the app and also a multi signal button in the center that advise you of what is he doing and that can be used to start the app.