# Create and import Anki cards

After saving history, with translate-shell.vim, you can import your history file to [Anki](https://apps.ankiweb.net/). The steps to do it are described below. I'll describe the way to create cards with audio. I've set the following format for keeping history: `g:trans_history_format = '%s;%t;%as;%at`. The table looks like in the following screenshot:

SCREEN

## Creating new type of cards

After opening Anki for the first time, I'll see the main window like on the screen:

SCREEN

Default card time have only two fields: _**Front**_ and _**Back**_. We have to create card type that supports adding audio files.

* Click on the _Add_ button and after that on the _Type_ button. See on the screen:

  SCREEN

* Click on the _Manage_ button:

  SCREEN

* Click on the _Add_ button:

  SCREEN

* Select template of type card to add and enter the name of type:

  SCREEN SCREEN

* Select created type and click on _Choose_:

  SCREEN

* Click on the _Fields..._ button and add two fields: `Front audio` and `Back audio`:

  SCREEN

* Press on the _Cards..._ button and `Front template` and `Back template` in the same way like on the screen:

  SCREEN

* Close ***Add*** window.

## Import translate-shell.vim history to Anki

* Click `File` -> `Import...` and select your history file.

  SCREEN

* Select created type of cards and deck to import the cards:

  SCREEN

* Copy all `mp3` files from directory with history file to Anki media directory. Default Anki media directory is: `~/Documents/Anki/UserName/collection.media/`.

* After this you can learn your cards with audio :1st_place_medal: 