### What is HDR controller?

HDR Controller is tool for managing apps that can activate windows HDR automatically, when get run. It automates the tedious task of switching between using HDR and not using HDR on Windows, for example when playing some HDR media, or game that doesn't automatically trigger it. With HDR controller one can select per monitor which app to activated automatically HDR when it gets started and keep HDR activated while is running. 
A requirement to use the app is a HDR capable monitor, which when detected will be added to the app's monitor settings. There two ways of apps that can be added.

 **Microsoft store apps** - selected from the combo with all installed apps from the Microsoft store.

 **Desktop apps** - selected with the browse button by selecting the wanted app's .exe file.


HDR Controller exposes functionality for apps to request HDR without being added per monitor for better HDR control. For example in [Energy Media Player](https://www.microsoft.com/store/apps/9P9ZH5FL1BFK) HDR Controller integration can be enabled and when HDR media gets played on HDR capable monitor, the media player automatically enables HDR(by adding itself into HDR controllers apps requesting HDR) and when the HDR media stops playing it automatically remove itself from HDR Controller and in turn stops Windows HDR.  
## How to install?
 By downloading the [latest release](https://github.com/IDimitrovDev/HDR-Controller/releases/) and extracting the two files from the zip archive. Then double click on the certificate HDRControllerPackage_1.0.1.0_x64.cer which will bring a window with information about the certificate. Choosing Install certificate will start the installation process. In the following window Local machine has to be selected and the on the next from Browse has to be selected Root Trusted certificate. After the certificate is installed, the msix file is ready to be installed by double clicking on it and selecting Install.

