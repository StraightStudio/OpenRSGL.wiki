# Welcome to the Stratwenty wiki!
> _This is not a complete project, just a sandbox-like app._

1. [Configuration file](https://github.com/pifagorua/Stratwenty/wiki/_new#1-configuration-file)
2. [Scene describing files](https://github.com/pifagorua/Stratwenty/wiki/_new#2-scene-describing-files)


## 1. Configuration file
To start using this engine you need to create _data/config.json_

Here is example:

```
# config.json
{
	"app_name"		: "Stratwenty",
	"app_author"		: "Dennis Softman",
	"app_version"		: "302e30312062657461",

	"width"			: 1280,
	"height"		: 720,
	"fullscreen"		: false,
	"scenes"		:
	{
		"Menu"		: "menu.json",
		"TestLobby" 	: "lobby.json"
	},
	"startscene"		: "menu.json",
	"textures" 		:
	{
		"play"		: "play.png",
		"menu_back"	: "background.png",
		"mario"		: "mario.png",
		"quit"		: "quit.png"
	},
	"background-audio"      : ["music/menu_01.ogg"]
}
```

Let's start from basics.
* _app_name_ - Name of game which will be displayed in window bar
* _app_author_ - Author name for info in menu. ( Soon )
* _app_version_ -  Will be displayed with _app_name_ in window bar

Then some very easy to understand parameters:
* _width_ - Width of window to be displayed
* _height_ - Height of window to be displayed
* _fullscreen_ - If _true_, window will be fullscreen with determined _width_ and _height_

Then something more complex:
* _scenes_ - Describes which scenes will be used in game. Every scene must be in format:
```
"scenes" :
{
        "SceneAlias" : "scenefile.json", 
        "SceneAlias2" : "scenefile2.json"
}
```
_scenefile.json_ and _scenefile2.json_ are files from _data/scenes_ folder

* _startscene_ - Scene which will be loaded at start of the game. (Main menu, etc.)
* _textures_ - Describes which textures will be used in game. Every texture must be unique, and be in format:
```
"textures" :
{
        "mario" : "mario.png",
        "luigi" : "luigi.png"
}
```
_mario.png_ and _luigi.png_ are files from _data/img/_ folder

* background-audio - Describes audio tracks which will be played in series. (Menu background music, etc.)

[^ On top ^](https://github.com/pifagorua/Stratwenty/wiki/_new#welcome-to-the-stratwenty-wiki)

## 2. Scene describing files
When we have successfully created _config.json_, we can create some scenes for our game!

Example:
```
# menu.json
{
	"name" : "Menu",
	"author" : "Dennis Mitten",
	"objects" :
	{
		"background" : 
		{
			"x"   : 0,
			"y"   : 0,
			"w"   : 1280,
			"h"   : 720,
			"textures" : ["menu_back"],
			"type" : "static"
		},
		"play_btn" :
		{
			"x"   : 100,
			"y"   : 100,
			"w"   : 86,
			"h"   : 48,

			"textures"	: ["play"],
			"type" 		: "button",
			"hover"		: "snd sounds/hover.wav",
			"click"		: "scn lobby.json"
		},
		"quit_btn" : 
		{
			"x"   : 100,
			"y"   : 200,
			"w"   : 86,
			"h"   : 48,

			"textures"	: ["quit"],
			"type" 		: "button",
			"hover"		: "snd sounds/hover.wav",
			"click"		: "quit"	
		}
	}
}
```
* _name_ - Scene name, must be one of _scenes_ from _config.json_
* _author_ - Scene author, now only displayed in terminal, as part of log.
* _objects_ - Describes actors on scene.

_objects_ objects parameters:
* _x_ - X coordinate of object on scene.
* _y_ - Y coordinate of object on scene.
* _w_ - width of object on scene.
* _h_ - height of object on scene.
* _textures_ - string array, which describes textures of object. ( Objects is spawned with first texture of this array )
* _type_ - type of object on scene. ( "static", "dynamic", "button" )
* _hover_ - only used when _type_:"button", describes action which will be done on mouse hover over this object.
* _click_ - only used when _type_:"button", describes action which will be done on mouse click over this object.

Other parameters will be added soon.

[^ On top ^](https://github.com/pifagorua/Stratwenty/wiki/_new#welcome-to-the-stratwenty-wiki)