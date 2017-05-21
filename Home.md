# Virtual Tissue Simulator (VTS) Cross-Platform GUI

The current [VTS GUI](http://www.virtualphotonics.org/software-silverlight-gui) is written in Silverlight and although Microsoft are supporting Silverlight through 2020, it is already unsupported in Chrome and FireFox browsers.

This cross-platform GUI is an Angular 2 application that uses the VTS library from [NuGet](https://www.nuget.org/packages/VirtualPhotonics.Vts/). Currently it has one of the panels ported over from the Silverlight application but the goal is to replace them all.

## Getting Started
To add the Angular 2 libraries, install the [npm package manager](https://docs.npmjs.com/getting-started/installing-node).

There is a file in the Folder Vts.Gui.Angular called package.json which defines which packages to install. 
Open a teminal window (command window in Windows) here and run the following command:
```
npm install
```
In Visual Studio 2010, 2013 or 2015, open the file <Vts.Gui dir>/src/Vts.Gui.sln

Rebuild the application to bring in the nuget packages, select Default.aspx and "Set As Start Page", run the application.