# Introductions
Assumptions:
- You have read 'How To Add Decorative Props' and added your object accordingly
- You are only interested in adding more varieties of X type of furniture
- You have this addon loaded (duh)

Translating your object to use the functionalities implemented by this addon is fairly simple: it is simply the case of assigning the correct furniture type and filling in the required fields in the config files.

The functionality itself is defined by the 'script_binding', which determines what class handles the goings-on of the physical object.

Exhaustive list of functional furniture types:
- `light`
- `stash`
- `workshop`
- `radio`
- `piano`

# Types

## Lights
An additional bone is required in the physical object's armature, named `bone_light` so that both the light emitter and particles move to that bone. This bone should be parented to the origin bone link, and assign `Joint Type` as Rigid so it doesn't move independently of the mesh.

### Item
| Parameter | Value |
|---|---|
| `placeable_type` | light |
| `use_condition` | true |
| `power_critical` | \<personal choice, not sure if its actually used, i use 0.2\> |
| `power_consumption` | 0 |
| `condition_bar` | power_progess_bar |
| `fuel_section` | \<personal choice\> |
| `script_binding` | item_device.bind |

### Physical Object
| Parameter | Value |
|---|---|
|`script_binding` | bind_light_furniture.init |
|`placeable_type` | light |
|`fuel_duration` | \<personal choice, measured in hours\> |
|`fuel_section` | \<same as item\> |
|`snd_turn_on` | \<personal choice, path to sound file\> |
|`snd_turn_off` | \<personal choice, path to sound file\> |
|`snd_on` | \<personal choice, path to sound file\> |
|`hide_bone_off` | \<personal choice, bone name needs be part of armature, will hide mesh connected to bone via vertex weights if turned off\> |
|`light_section` | \<same name as section defined below\> |

### Light Definition
| Parameter | Value |
|---|---|
| `type` | \<0-Direct 1-Point 2-Spot 3-OMNIPART 4-Reflected\> |
| `cone_angle` | \<define if using type spot\> |
| `color` | \<`red,green,blue,alpha` or range from 0 to 1\> |
| `range` | \<personal choice, measured in meters\> |
| `has_shadows` | \<personal choice, not very accurate, looks awful if placed within the mesh\> | \<honestly not too sure what the effect of these are, left them as default as seen in Glowsticks mod>
| `volumetric` | true |
| `volumetric_distance` | 0.5 |
| `volumetric_quality` | 0.5 |
| `volumetric_intensity` | 0.5 |


## Stashes
### Item
| Parameter | Value |
|---|---|
|`placeable_type` | stash |

### Physical Object
_Must inherit the `inv_backpack` section (e.g. `[placeable_blue_box]:inv_backpack`)_
| Parameter | Value |
|---|---|
|`capacity` | {number} |
|`placeable_type` | stash |

## Workshop
### Item
| Parameter | Value |
|---|---|
| `placeable_type` | workshop |
### Physical Object
| Parameter | Value |
|---|---|
| `script_binding` | bind_workshop_furniture.init |
| `placeable_type` | workshop |

## Radio
### Item
| Parameter | Value |
|---|---|
| `placeable_type` | radio |
### Physical Object
| Parameter | Value |
|---|---|
| `script_binding` | placeable_radio.init |
| `placeable_type` | radio |

## Piano
### Item
| Parameter | Value |
|---|---|
| `placeable_type` | piano |
### Physical Object
| Parameter | Value |
|---|---|
| `script_binding` | bind_piano_furniture.init |
| `placeable_type` | piano |


## Comments:
Quite often, the placeable_type of items is not used in scripts, but is useful in case there is a need for classifying the different furniture types for each section. For the moment, there is no differentiation between items and physical objects as far as the placeable_type is concerned but this may be changed in the future. For now, such differentiation can be done by comparing their 'class' fields.
