# Introduction

Every chart is defined within a JSON file. It contains all the informations needed to load and play the remix/minigame.

Technically speaking, the song is a *dictionnary* containing all the properties and events of the stage.

**/!\ THE ORDER OF THE PROPERTIES DOESNT MATTER, AND THE AMOUNT OF NEW LINES AND SPACES WON'T CHANGE ANYTHING.** You could very well write each character in it's own line, or write the whole chart on one sigular line, it won't make a difference. The formatting is just made for readability purposes.

What *does* matter though is making sure **all the properties are separated by commas** (","). Or else, the engine won't be able to load the chart correctly.
 
# Song header

## Properties

### `name`
The name of the chart. Could be used for display purposes.

### `bpm`
The starting bpm that the song will use.

### `time_signature`
The length of a bar, in terms of beats.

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
