# languagepack
languagepack is [json file](https://wikipedia.org/wiki/JSON) that have information about text, that will be shown in game.

## How to create custom languagepack
In this tutorial i will show steps needed to create your languagepack.
### 1. Choose your language.
Make sure your custom language exist in [utf-8 encoding](https://wikipedia.org/wiki/UTF-8).
### 2. Create file
File name MUST:

* start with any number. (don't choose numbers that already used by any languagepack in your folder) 
* have _ (underscore) after chosen number.
* have custom name after underscore 
* be .json (obviously) \r

And MUST NOT:

* have underscore anywhere else, but after custom number
* have dot (.) anywhere else, but before "json"

ex. 0_eng.json, 1_rus.json, 2_french.json, 2005_Damir.json

Otherwise game can crash at any moment
### 3. Translate!
Lets take a look on original 0_eng.json: at the beginning it looked like this:
```
{
    "yes": "yes",
    "no": "no",
    "0": "Create new save [1]",
    "1": "Load existing save [2]",
    "2": "Choose your save name",
    "3": "This save already exist. Overwrite save? [y/n]",
    "4": "Choose your save"
}
```