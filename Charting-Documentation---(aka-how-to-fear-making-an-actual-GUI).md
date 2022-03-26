# Introduction

Every chart is defined within a JSON file. It contains all the informations needed to load and play the remix/minigame.

Technically speaking, the song is a *dictionnary* containing all the properties and events of the stage.

**/!\ THE ORDER OF THE PROPERTIES DOESNT MATTER, AND THE AMOUNT OF NEW LINES WON'T CHANGE ANYTHING.** The formatting is just made for readability purposes.

What *does* matter though is making sure **all the properties are separated by commas** (","). Or else, the engine won't be able to load the chart correctly.

This charting guide is mostly written so I can remember how it works, if I ever forget (Or for people wanting to pick the project back up).
 
# Song header

## Properties

| Property                  | Decription                                                                                       |
|---------------------------|--------------------------------------------------------------------------------------------------|
| `name`                    | The name of the game/remix. Could be used for display purposes                                   |
| `bpm`                     | Starting bpm of the song                                                                         |
| `time_signature`          | The length of a bar, in terms of beats. (a 4/4 song will have a time signature of 4)             |
| `music_path`              | Path used to load the music.                                                                     |
| `loop`                    | Is the music going to loop? (Practice theme)                                                     |
| `audio_offset` (optional) | The beggining of the song. (**In seconds**). Useful for delayed audio                            |
| `input_margin` (optional) | Leniency of the input system (**In seconds**). Useful for slow or fast songs                     |
| `minigames`               | List`[]` of minigame identifiers that the song will use. (Check `routing` for more informations) |
| `patterns`                | List`[]` of patterns that the song will use. (Check `Patterns` for more informations)            |
| `starting_minigame`       | Identifier of the first minigame of the song/remix                                               |
| `chart`                   | Actual chart of the song. (Check `Charting` for more informations)                               |

### Routing
Minigames are loaded using an identifier.
The engine will try to find the scene associated to that identifier using the `data/scene_route.json` file.

For example, if you load the minigame with the identifier `min_xyz`, and the following line is in the routing file:
```json
{
  "routes": [
    {"name":"min_xyz","path":"res://minigames/min_xyz/min_xyz.tscn"}
  ]
}
```

The scene `min_xyz.tscn` will be instanciated.

### Patterns
If a pattern is correctly loaded, it will then be able to be used in the chart, using a `pattern` cue. (For further informations, check the **Charting** section)
*Example, pattern with identifier `min_xyz` will try to load the file at the path `data/patterns/min_xyz.json`.*

## Example header file

```json
{
  "name":"Debug Remix",
  "bpm":149,
  "time_signature":4,

  "loop":false,
  "music_path":"res://assets/music/misc/mus_worn_out_tapes.mp3",

  "input_margin":0.05,
  "audio_offset":0,

  "starting_minigame":"min_bird",
  "minigames": ["min_debug", "min_bird"],
  "loaded_patterns":["min_debug"],

  "chart": []
}
```

# Charting

The chart of the song is a list of cues, all inside the `chart` property.

Like the song header, the formatting is just written in that way for readability purposes. Just don't forget to add a comma at the end of each cue.

## Properties

```json
"chart": [
    {"type":"__", "name":"__", "bar":0, "beat":0}
]
```
*Average structure of a cue*

```json
"chart": [
    {"type":"event", "name":"__", "value":"__", "bar":0, "beat":0}
]
```
*Sometimes, the cue will have a `value` property. It is especially true for `event` type of cues...*

### `type`
The type of the cue used. Here are all the ones you can use:

| **Input type** | **description**                                                                                                      | **name**                                     |
|----------------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| `sfx`          | Usually plays a sound                                                                                                | Identifier of the sfx (like `"snd_cowbell"`) |
| `event`        | Controls the flow of the game. Can be minigame specific or built in the engine. (Check events for more informations) | Identifier of the envent                     |
| `input`        | Indicates to the engine that an input is intended at that point of the song.                                         | What type of input is expected               |
| `pattern`      | Will load a pre-defined pattern at that position of the song. (Check `patterns` for more informations)               | Identifier of the pattern                    |

### `bar` and `beat`
Those two properties describes the position of the cue in the chart. No matter in which order you put the cues in, it'll always be sorted in order of appearance in the end.

If the time signature is 4 for example, each beat will be defined as `{0,0} {0,1} {0,2} {0,3} {1,0} {1,1} {1,2} {1,3} ...  {x,y} ...`, `x` being the bar and `y` being the beat.

### `"repeat":x , "interval":y` *(OPTIONAL)*

```json
"chart": [
    {"type":"__", "name":"__", "bar":0, "beat":0, "repeat":"_x", "interval":"_y"}
]
```
*Optionally, you can choose to repeat the cue `_x` times at an interval `_y`(In BEATS).*

*You MUST add both properties in order for it to work.*

## Built-In Events

* `load_minigame`: "switches" to the desired minigame. `value` is the identifier of the minigame.
* `change_bpm` : Changes the bpm of the song. `value` is the new desired bpm. *The `bar`  and `beat` defines the starting reference point of the new BPM. It is strongly advised to* ***NOT*** *add an event in between two beats.*

## Examples

```json
    {"type":"event", "name":"load_minigame", "bar":3, "beat":3.5, "value":"min_debug"},

    {"type":"event", "name":"set_dancers", "bar":3, "beat":3.9, "value":true},

    {"type":"pattern", "name":"single_cube", "bar": 4, "beat":0 , "repeat":4, "interval": 1.5},
    {"type":"pattern", "name":"single_cube", "bar": 5, "beat":2 },

    {"type":"pattern", "name":"single_cube", "bar": 6, "beat":0, "repeat":3, "interval":1.5 },
    {"type":"pattern", "name":"double_cube", "bar": 7, "beat":0 },
    {"type":"pattern", "name":"double_cube", "bar": 7, "beat":2 },

    {"type":"event", "name":"load_minigame", "bar":7, "beat":3.7, "value":"min_bird"},

    {"type":"sfx", "name":"snd_chirp", "bar": 8, "beat":0 },
    {"type":"sfx", "name":"snd_chirp", "bar": 8, "beat":1 }
```

*Some cues and events.*

![](https://media.discordapp.net/attachments/634402259421102082/920389488000266240/unknown.png)

*Content of the `data/patterns/min_debug.json` file, describing all it's patterns.*