### Configuration

Mandatory attributes are **name** and **path**, name has to be unique, rest of attributes and elements are optional. See example below:

```xml
    <Script name="allDirectoriesinPath" 
            description="Write all directories and files in argument dir" 
            path="allDirectoriesinPath.bat"   
            arguments="E:\GitHub\Scriper\ScriperSol\Scriper\bin\Debug\netcoreapp3.1" 
            inSystemTray="true" 
            outputWindow="true">
      <TimeSchedules />
      <FileOuput path="log.txt" />
    </Script>
```
#### Attributes and Elements
* name - script name
* description - script description
* path - script file path
* arguments - script arguments
* inSystemTray - allow to add script to system tray context menu and run it
* outputWindow - determines if output window will be opened -> script output will be written there
* TimeSchedules - *not implemented yet*
* FileOuput
  * path - path to script output file -> script output will be written there
* Order - define order of script in collection and UI