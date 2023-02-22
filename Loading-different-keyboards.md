By default, OKGO ships with a selection of example keyboards. Some of these are specific to particular games, while others are generic interfaces that can be used across many games. It may often be helpful to use the generic keyboards to test out how useable a game is, and then decide which keys you need and design your own keyboard for a specific game. 

But default OK, Game On will load this folder of bundled keyboards, but you can also or load a particular file directly. 

## OKGO settings

Right click on the OKGO interface and select "Settings". In the "Visuals" view, you have an option to change the startup keyboard. If you'd like to edit or copy the built-in keyboards, make a copy of them here and use this as your default location.

![Screenshot showing settings for startup keyboard](https://user-images.githubusercontent.com/12151404/220684782-5107314d-8897-4ada-a476-7a23fd3f5627.PNG)

## Launching files directly

OK Game On can launch keyboards directly:

- A single XML file - right click on the file in Windows Explorer and select "Open with OKGameOn..."
- A folder containing multiple XML files - right click on the folder in Windows Explorer and select "Open with OKGameOn...". This will open a menu listing the files that can be opened
- A single .okgo file - double click the file to launch automatically 

To make your own .okgo file for a single interface, you just need to take a working XML keyboard file and rename it `.okgo` instead of `.XML`. If you want multiple keyboards included, either as a list of keyboards to select from or to provide hidden extra keyboards (only accessible through keys which link to them) then make a `.ZIP` file containing all the keyboards and rename from `.ZIP` to `.okgo`