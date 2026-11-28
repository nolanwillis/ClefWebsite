# Dev Log #7: The UI Manager and Save System

*Published on November 28, 2026 by **Nolan Willis***

In the tentative list outlining the features of the vertical slice in Dev Log #2, there is a bullet for the game HUD. It really should be amended to say any UI required for the vertical slice to run. It’s easy enough to make functional UI components by passing wireframes into an AI agent, but orchestrating them together is the hard part. So I built a `UIManager` inspired by UE5’s CommonUI. Saving is extremely boring, and not strictly required, but for me at least, a title screen, settings menu, save loading screen, and pause menu go a long way in making a demo look competent. 

## UI Manager 

The UI is divided into four layers: Game, GameMenu, Modal, and Menu. Each layer has a corresponding control in the scene. These controls are treated like stacks, using a FIFO ordering during insertion and removal, implicitly controlling the z-index of each child. This makes back buttons way easier. Every time new scene is loaded, the new scene is responsible for refreshing the UIManager’s references to these layer controls.  

![UI layers](../assets/devlog_7/ui_layers.png)

The `UIManager` is responsible for loading all the UI on startup, storing them in a dictionary with a string key. It also exposes an interface for managing the controls in each layer. Namely `push_control_to_layer(...)`, `remove_control_from_layer(...)`, and `pop_layer(...)`. 

Example: 
The user clicks the settings menu button in the PauseMenu.
The button handler calls `UIManager.add_control_to_layer("GameMenu", "SettingsMenu")`, which adds the SettingsMenu to the GameMenu control.
The user clicks the exit button on the SettingsMenu.
The exit button handler calls `UIManager.pop_layer("GameMenu")`, removing the SettingsMenu control and showing control added before the SettingsMenu (in this case the PauseMenu).

![Adding control to the scene drawing](../assets/devlog_7/adding_control_to_scene_flow.png)

## Save System 

The save system can save anything that needs to persist (player location, player current health, ability unlocks, etc.) It can be expanded to store data in multiple formats (uses JSON for development). It also supports multiple game slots, allowing multiple games to be loaded and progressed through separately.

### SaveCodec
Abstract class used by the `SaveManager` to convert data between dictionaries and a data format. 

Defines the following methods:
- `encode(data: Dictionary) -> PackedByteArray`: converts a dictionary into a `PackedByteArray` in the implementing subclass's format. 
- `decode(bytes: PackedByteArray) -> Dictionary`: converts a `PackedByteArray` in the implementing subclass's format into a dictionary. 
- `get_extension() -> string`: returns the file extension of the implementing subclass's format. 

json_save_codec.gd 

```
class_name JsonSaveCodec
extends SaveCodec

func encode(data: Dictionary) -> PackedByteArray:
	return JSON.stringify(data, "\t").to_utf8_buffer()

func decode(bytes: PackedByteArray) -> Dictionary:
	var text := bytes.get_string_from_utf8()
	var parsed: Variant = JSON.parse_string(text)
	if parsed is not Dictionary:
		push_error("JsonSaveCodec: failed to parse save data as Dictionary.")
		return {}
	return parsed

func get_extension() -> String:
	return "json"
```

### Saveable
Abstract class for any entity that saves state though the `SaveManager`. 

Defines the following methods and properties:
- `save_id: String`: Identifier used as the key for this object in the save file (e.g. player, locked_gate, etc).   
- `save_state() -> Dictionary`: puts all the variables of the object that need to be saved into a dictionary and returns it. 
- `load_state(data: Dictionary) -> void`: takes a dictionary and loads its data into the corresponding variables of the object.

Since GDScript only supports single-child inheritance, every object that needs to be saved, will need to have a "save" version of itself, which has a reference back to the real object and implements the Saveable interface. The Saveables add themselves to the same group when they enter the scene tree to make saving all the Saveables easier.

player_saveable.gd

```
class_name PlayerSaveable
extends Saveable

@export var player: CharacterBody2D
@export var health: Health
@export var movement: Movement
@export var piano_string: PianoString

func save_state() -> Dictionary:
	return {
		"position": [player.global_position.x, player.global_position.y],
		"health": health.save_state(),
	}

func load_state(data: Dictionary) -> void:
	var pos: Variant = data.get("position")
	if pos is Array and pos.size() == 2:
		player.global_position = Vector2(float(pos[0]), float(pos[1]))
	player.velocity = Vector2.ZERO
	if piano_string != null:
		piano_string.set_piano_string_state(PianoStringState.StateName.IDLE)
	if movement != null:
		movement.set_movement_state(MovementState.StateName.FALLING)
	var health_data: Variant = data.get("health")
	if health != null and health_data is Dictionary:
		health.load_state(health_data)
```

### SaveManager
Every game save takes up a slot, the `SaveManager` provides the main interface for saving and loading games into/from these slots. Every slot has a corresponding save file on disk.  

Defines the following methods and parameters: 
- `SAVE_DIR`: where save files are saved. 
- `SLOT_COUNT`: how many save slots are allowed.
- `START_SCENE`: scene loaded when a new game is started. 
- `codec`: SaveCodec: used to serialize and deserialize data.  
- `save_game(slot: int = 0)` -> Error: creates the save payload dictionary that contains the Saveable's data, then writes it to a file.   
- `load_game(slot: int = 0)` -> Error: reads all the saved data in the file, and writes the data to the Saveables.  
- `delete_save(slot: int = 0)` -> Error: deletes the save file for the specified slot.
- `start_new_game(slot: int 0)` -> Error: starts a new save file for the specified slot discarding any existing save.  

How saving works
1. Goes through all the Saveables in the scene and adds their `save_id` and data dictionary (returned from the `save_state()` method) as a key value pair in an entities dictionary.
2. Gets the root of the current main scene so its path can be put in the payload. 
3. Constructs the payload dictionary, with the version number, meta data (date/time, unix time, current main scene path), a global dictionary for global state, and the entities dictionary created above. 
4. Opens the file the passed in slot for writing. 
5. Uses the codec to encode the payload dictionary into a `PackedByteArray`. 
6. Writes the `PackedByteArray` to the open file. 
7. Emits a signal with the slot number, to tell listeners this slot was saved. 

Payload dictionary

```
var payload := {
		"version": CURRENT_VERSION,
		"meta": {
			"saved_at": Time.get_datetime_string_from_system(),
			"timestamp": Time.get_unix_time_from_system(),
			"scene": current_scene.scene_file_path if current_scene != null else "",
		},
		"global": global_state.duplicate(true),
		"entities": entities,
	}
```

How loading works
1. Opens the file for the passed in slot reading. 
2. Gets the bytes from the file in a `PackedByteArray`. 
3. Decodes the `PackedByteArray` into a payload dictionary using the codec. 
4. Gets the current main scene, compares its path to the scene path stored in the payload. If they don't match switch scenes using `change_scene_to_file(...)` passing in the scene path stored in the payload.
5. Now the correct main scene is loaded, it goes through each `Saveable` in the map, finding its entry in the entities dictionary of the payload using its save_id, and transfers the data into the `Saveable` using `load_state(...)`.
6. Emits a signal with the slot number, to tell listeners this slot was loaded. 

The two lists above miss a few trivial steps. Another thing worth noting is the payload format only saves data for one level. Its topology would have to change once there are multiple game levels.

The `SaveManger` also implements Godot's builtin `_notification(...)` function to receive the notification for the game window being closed: `NOTIFICATION_WM_CLOSE_REQUEST`. If it’s detected, it calls a helper, `_save_on_exit()`, which calls `save_game(...)` on non-web builds. I might add a timed autosave, but right now saving on exit and at certain progress milestones should work just fine. 

With the save system and `UIManager` implemented, I added `main.tscn`, which displays a basic main menu and save slot selection menu. Below are the wireframes for those menus: 

![Main and save slot wireframes](../assets/devlog_7/main_and_save_slot_menu.png)

When selecting an empty slot, the slot selection menu uses `SaveManager.start_new_game(...)` with the slot number corresponding to the slot card selected. `sandbox.tscn` is the default `START_SCENE`, this is where a new game will start. If `sandbox.tscn` was just started from initially, since it loads the `SaveManager` on start as an autoload, when the window is closed, the `SaveManager` will overwrite the first slot, which is fine for testing.
