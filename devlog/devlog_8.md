# Dev Log #8: Abilities and Effects

*Published on December 14, 2026 by **Nolan Willis***


A concrete system of abilities and effects would make implementing future abilities much easier. Most abilities have a windup and cooldown phase, and re-implementing them for every ability is a complete waste of time. There should be a base class that takes care of an abilities’ lifecycle for us. For effects, being able to encapsulate specific effects (e.g. healing, damage, knockback, stun, etc) and slot them into abilities, makes it much easier to expand abilities down the road. 

Another aspect of abilities that the current three — piano string, slash, and ground slam — do not address is interrupts and parries. For example, using the piano string on an enemy who is winding up an attack, should interrupt that attack. Eventually I’d like to introduce a rhythmic parry system, similar to games like Batman: Arkham Night or Ryse: Son of Rome to add more depth to combat. So it made sense to incorporate the ability side of the parry system, while creating a base ability class.

Ability
- Base abstract class for all abilities used by the player and enemies.
- All abilities are broken into four phases: idle, windup, active, and cooldown.   
- Exposes the following ability lifecycle methods that are called but defined by implementing subclasses: `on_windup()`, `on_activate()`, `on_cooldown_start(end_type: Endtype)`, and `on_cooldown_end()`. 
- Abilities can end for different reasons. If ability ends by being cancelled, it goes back to idle with no cooldown.    
- Abilities can be triggered on press or hold. For press, it starts in the windup phase and progresses. For hold, if the button is released in the windup phase, the ability is cancelled; otherwise if the button is released in the active phase the ability is completed. Held abilities remain in the active phase until release.  

ability.gd

```
## Abstract base class for all abilities. Owns activation, timing, energy cost, cooldown_time, parrying and interrupting.

@abstract
class_name Ability
extends Node2D

signal started
signal ended(reason: EndType)

enum Phase { IDLE, WINDUP, ACTIVE, COOLDOWN }
enum EndType { COMPLETED, PARRIED, INTERRUPTED, CANCELLED }
enum ActivationMode { PRESS, HOLD }

## Input action that triggers this ability. Leave empty on NPCs.
@export var input_action: StringName
## RESS goes straight from activating to cooldown. HOLD stays active until the input is released.
@export var activation_mode: ActivationMode = ActivationMode.PRESS

@export_group("Timing (seconds)")
## How long until this ability can be used again.
@export var cooldown_time: float = 0.0
@export var windup_time: float = 0.0

@export_group("Counterplay")
@export var parryable: bool = false
## Parryable during this many seconds at the end of the windup.
@export var parry_window: float = 0.25
@export var interruptible: bool = true
## Applied to the user when this ability is parried.
@export var parried_effects: Array[Effect] = []
## Applied to the user when this ability is interrupted.
@export var interrupted_effects: Array[Effect] = []

var _current_phase: Phase = Phase.IDLE
var _time_left_in_phase: float = 0.0
var _current_end_type: EndType = EndType.CANCELLED

@onready var user := get_parent() as CharacterBody2D

func _unhandled_input(event: InputEvent) -> void:
	if input_action.is_empty():
		return

	if event.is_action_pressed(input_action):
		trigger()
	elif activation_mode == ActivationMode.HOLD and event.is_action_released(input_action):
		# Letting go during the windup calls it off, so there's no cooldown.
		if _current_phase == Phase.WINDUP:
			end(EndType.CANCELLED)
		elif _current_phase == Phase.ACTIVE:
			end(EndType.COMPLETED)

func _physics_process(delta: float) -> void:
	if _current_phase != Phase.WINDUP and _current_phase != Phase.COOLDOWN:
		return

	_time_left_in_phase -= delta
	if _time_left_in_phase > 0.0:
		return

	if _current_phase == Phase.WINDUP:
		_set_phase(Phase.ACTIVE)
	else:
		_set_phase(Phase.IDLE)
		on_cooldown_end()

## Called when the windup begins.
func on_windup() -> void:
	pass
## Called once, when the ability takes effect.
func on_activate() -> void:
	pass
## Called when the cooldown begins.
func on_cooldown_start(end_type: EndType) -> void:
	pass
## Called when the ability is ready again after a cooldown.
func on_cooldown_end() -> void:
	pass

## Starts the ability. Returns false if it's running, cooling down or not allowed.
func trigger() -> bool:
	if not can_activate():
		return false
	# Emitted first, because a PRESS ability with no windup is over before this returns.
	started.emit()
	_set_phase(Phase.WINDUP)
	return true

## True if the ability is idle, so trigger() would start it.
func can_activate() -> bool:
	return _current_phase == Phase.IDLE

## Stops a winding up or active ability. Does nothing to a cooldown that has already started.
func end(type: EndType = EndType.CANCELLED) -> void:
	# If idle or cooling down there is nothing to end. 
	if _current_phase == Phase.IDLE or _current_phase == Phase.COOLDOWN:
		return

	# So other methods know what end type we're ending on.
	_current_end_type = type

	# If it's end type is CANCELLED go the idle.  
	if type == EndType.CANCELLED:
		_set_phase(Phase.IDLE)
		ended.emit(type)
		return 
	# Otherwise enter the COOLDOWN phase. 
	_set_phase(Phase.COOLDOWN)

func is_parryable() -> bool:
	return parryable and _current_phase == Phase.WINDUP and _time_left_in_phase <= parry_window

func is_interruptible() -> bool:
	return interruptible and is_running()

## Returns false if the ability couldn't be parried right now.
func parry(by: Node) -> bool:
	if not is_parryable():
		return false
	end(EndType.PARRIED)
	_apply_effects_to_user(parried_effects, by)
	return true

## Returns false if the ability couldn't be interrupted right now.
func interrupt(by: Node) -> bool:
	if not is_interruptible():
		return false
	end(EndType.INTERRUPTED)
	_apply_effects_to_user(interrupted_effects, by)
	return true

## True while winding up or active. The cooldown doesn't count.
func is_running() -> bool:
	return _current_phase == Phase.WINDUP or _current_phase == Phase.ACTIVE

func get_remaining_cooldown() -> float:
	return _time_left_in_phase if _current_phase == Phase.COOLDOWN else 0.0

# Helper for setting the next phase.
func _set_phase(next: Phase) -> void:
	_current_phase = next

	match next:
		Phase.WINDUP:
			_time_left_in_phase = windup_time
			on_windup()
			# A hook may have ended the ability.
			if _current_phase == Phase.WINDUP and windup_time <= 0.0:
				_set_phase(Phase.ACTIVE)
		Phase.ACTIVE:
			on_activate()
			# If this is a press ability, go right to the COOLDOWN phase. 
			if _current_phase == Phase.ACTIVE and activation_mode == ActivationMode.PRESS:
				_set_phase(Phase.COOLDOWN)
		Phase.COOLDOWN: 
			_time_left_in_phase = cooldown_time
			on_cooldown_start(_current_end_type)
			ended.emit(_current_end_type)

# Helper for applying the parry and interrupt effects.
func _apply_effects_to_user(effects: Array[Effect], source: Node) -> void:
	var receiver := EffectReceiver.of(user)
	if receiver == null or not receiver.enabled:
		return
	for effect in effects:
		effect.execute(receiver, source)
```

## Light Chord (Piano String V2)

LightChord 
- Replacing PianoString.
- The state machine from before is replaced with three, disconnected states that house the logic for swinging, pulling the user to the target and pulling the target to the user. 
- Constantly searches for the closest target, if one is found it's selected. 
- Allows effects to be applied to attached targets (more on this below).  

LightChordTarget
- Formalizes items the `LightChord` can attach to. 
- Has a public interface used by the `LightChord` to determine if the chord can select it. 
- Has three different actions: swing, pull_user, and pull_target. This is exposed in the editor and used by light_chord.gd to determine which state it should use when triggered.
- Defines a select region with `radius`, `arc_degrees`, and `arc_direction_degrees` variables, allowing to edit the select region to be a circle or a pie slice in a specific direction. This is denoted by a purple debug line in the editor. 
- Also has a `selection_changed(is_selected: bool)` signal for notifying other systems  the target has been selected or deselected. 

![Editable select region for light chord target](../assets/devlog_8/select_region.png)

LightChordTargetVisual
- Placed as a component on the item serving as a `LightChordTarget`. Has an `on_sprite` and `off_sprite` that are switched based on the value received by the `selection_changed(...)` signal. 
- If no off_sprite is selected, the on_sprite is hidden and the visual is nothing (used by selected enemies). 

![Light chord visuals](../assets/devlog_8/light_chord_target_visuals.png)

## Effects

Effect  
- Abstract base class for every effect that extends Resource. 
- Has one function: execute(receiver: EffectReceiver, _source: Node) -> void, which is defined by implementing subclasses. 
- Can't contain any entity specific information, since it's a reusable resource.

Effect Receiver
- Placed on game entities to expose their components to the ability system. 
- Has an exposed variable for each component, set in the editor. All effects check to ensure the reference to a component is not null before attempting to use it.
- In larger projects with hundreds of components, this system would be cumbersome, given that each component must have a corresponding variable in the effect_receiver. In that case searching for components directly, although slower then grabbing a reference from the effect_receiver, would be the better approach. In that case the receiver in effect.gd's execute(...) function would just be a Node. 

Effect Box
- An Area2D that applies a selected effect to every body it overlaps that has an effect_receiver. 
- Defines a time interval for repeat effect applications and uses a dictionary to keep track of when to apply the effect next. 
- This is how the sword ability (once slash) applies damage. It adds a collider as a child of an effect_box component, and sets the effect of the effect_box to a DamageEffect.      
    
Right now the demo is very generic and not very fun to play. The ability/effect systems and light string rework was the first step in an effort to make combat and movement fun. If there isn’t something satisfying about playing the game, there isn’t much point in playing it. I’m hoping adding parrying and more interesting abilities in the future will help.

This'll be the last dev log of 2026, and I’ve decided to start creating devlogs on a bi-weekly basis, instead of weekly. I’m spending a lot of time writing devlogs instead of developing and I like posting a new release with each devlog, but doing weekly releases maxes out my GitHub Action usage for the month after the three releases.
