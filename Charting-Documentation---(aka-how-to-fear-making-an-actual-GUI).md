# Introduction

Every chart is defined within a JSON file. It contains all the informations needed to load and play the remix/minigame.

Technically speaking, the song is a *dictionnary* containing all the properties and events of the stage.

**/!\ THE ORDER OF THE PROPERTIES DOESNT MATTER, AND THE AMOUNT OF NEW LINES WON'T CHANGE ANYTHING.** The formatting is just made for readability purposes.

What *does* matter though is making sure **all the properties are separated by commas** (","). Or else, the engine won't be able to load the chart correctly.
 
# Song header

## Properties

### `name`
The name of the chart. Could be used for display purposes.

### `bpm`
The starting bpm that the song will use.

### `time_signature`
The length of a bar, in terms of beats.

### `music_path`

Path used to load the music.

### `loop`

Defines if a music is looping or not.

For example, 4/4 songs will be defined as `"time_signature":4`, whereas 3/4 songs will use `"time_signature":3`.

### `minigames`

The minigames that the remix/game will use. It is defined by an *list* `[]` of identifiers.

Those identifiers are linked to scenes in the project. If you want to learn more about it, check the `data/scene_route.json` file.

### `starting_minigame`

This is simply the identifier of the minigame that will be displayed at the start of the song.

### `loaded_patterns`

The patterns that will be loaded and used throughout the remix/minigame. It is defined by an *list* `[]` of identifiers.

If a pattern is correctly loaded, it will then be able to be used in the chart, using a `pattern` cue. (For further informations, check the **Charting** and **Loading patterns** sections.)

*Example, pattern with identifier `min_xyz` will try to load the file at the path `data/patterns/min_xyz.json`.*

### `chart`

Check the **Charting** section.

## Example

![example](https://media.discordapp.net/attachments/634402259421102082/920283560794009620/unknown.png)

# Charting

The chart of the song is a list of cues, all inside the `chart` property.

Like the song header, the formatting is just written in that way for readability purposes. Just don't forget to add a comma at the end of each cue.

## Properties

### `type`

The type of the cue used. Here are all the ones you can use:
* `sfx` : Usually plays a sound. The `name` defines the name of the sound that needs to be played.
* `event` : Launches a minigame-specific event, to control the flow of the game. Although this is generally used for events specific for the minigame, there are general built-in events used to control the flow of the remix itself. (Check the *Built-In Events* section).

(!) The `value` property is often used alongside the `event` type! It's use is different depending on what you want to do.

* `input` : Indicates to the engine that an input is intended at that point of the song.

* `pattern` : Will load a pre-defined pattern at that position of the song. A pattern is just a bunch of cues put together in order to form one. It makes the chart less verbose and more versatile. (To understand how a pattern is defined, check the `data/patterns` folder.)

### `name`
Depends on what `type` of cue you're using. On the general case, it defines the identifier of the sfx you want to play, event you want to launch, type of input, name of pattern, etc.

### `bar` and `beat`
Those two properties describes the position of the cue in the chart. No matter in which order you put the cues in, it'll always be sorted in order of appearance in the end.

If the time signature is 4 for example, each beat will be defined as `{0,0} {0,1} {0,2} {0,3} {1,0} {1,1} {1,2} {1,3} ...  {x,y} ...`, `x` being the bar and `y` being the beat.

### `"repeat":x , "interval":y` *(OPTIONAL)*

Repeat the current cue `x` times, with a `y` interval between two cues (IN BEATS).

If you add a `repeat` property, you MUST add an `interval` property as well. 

## Built-In Events

* `load_minigame`: "switches" to the desired minigame. `value` is the identifier of the minigame.
* `change_bpm` : Changes the bpm of the song. `value` is the new desired bpm. *The `bar`  and `beat` defines the starting reference point of the new BPM. It is strongly advised to* ***NOT*** *add an event in between two beats.*

## Examples

![](https://media.discordapp.net/attachments/634402259421102082/920381800990257222/unknown.png)

*Some cues and events.*

![](https://media.discordapp.net/attachments/634402259421102082/920389488000266240/unknown.png)

*Content of the `data/patterns/min_debug.json` file, describing all it's patterns.*