Is there a platform that you want to run the Modern Set Editor on that doesn't have a download available? No problem! Building the project for yourself should be quick and easy.

## Requirements
* [NodeJS](https://nodejs.org/en/download)

## Step 1. Download the source code
You can do this very easily by going to the [Modern Set Editor Github](https://github.com/J-N-R/SET-File-Editor), clicking the "**Code**" button, and clicking "**Download zip**."
![Downloading source code from Github](https://user-images.githubusercontent.com/80438344/229421526-baecf373-c3b8-4a16-82d3-e82b7804cccb.png)

## Step 2. Open the source code in a terminal
Once you have the source code downloaded, extract the zip file, and open it in a terminal. The way you do this is different depending on your platform. 

### Mac and Linux
On Mac and Linux, the terminal is its own application. So find your terminal app, and run it. Next, to open your folder in the terminal, type in "cd" followed by the file path of your folder.

Example command:
```
cd "Downloads/Set-File-Editor"
```

### Windows
On windows, you can open a folder in a terminal either by using the command prompt or the windows powershell. The simplest way you can do this is by opening your folder normally, type in "cmd" in the file path, and hitting enter.
![Using the windows explorer to open command prompt](https://user-images.githubusercontent.com/80438344/229422784-2ff82378-f009-4045-a162-15024f014b28.png)

## Step 3. Install dependencies
Once you have your terminal open, copy and paste the following command into your terminal, and run it. This will automatically install what you need to build the app for yourself.
```
npm install
```

## Step 4. Run the 'package' script.
Once all the dependencies are installed, you can build the app by running this command:
```
npm run package
```
With that, you should be finished! The now built app will be located in Set-File-Editor/dist as either an exe, appimage, or dmg, depending on your platform.