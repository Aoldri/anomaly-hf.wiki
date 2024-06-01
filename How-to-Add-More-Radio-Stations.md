Assumptions:
- You have this addon loaded (duh)
- You have music you want to put in

# 1. Preparing your sounds
Sounds in STALKER have a few requirements:
- Must be mono (if playing in the world)
- Must be 41000Hz
- Must be a `.ogg` file

To satisfy the above requirements, we can use Audacity, but this can be achieved with other audio manipulation programs.

For mono, see `Tracks > Mix > Mix Stereo Down to Mono`\
For 41000Hz, see `Tracks > Resample...`\
For .ogg, just export as an `.ogg` file.

It's also good practice to normalise your audio, then adjust the volume accordingly in the next stage.

If you have a lot of sounds to process, I suggest making a macro in Audacity which can perform these steps quickly on a batch of sounds.

Then place these sound files in `sounds\radio\<personal choice>`.

If you have adverts you want played, place them in a separate folder in `sounds\radio\`.

# 2. Commenting your sounds
STALKER requires comments to your sound files to determine the type of sound it is, its volume, and its range for both players and NPCs.

To do this, we can use the [Sound Attribute Viewer and Tweaker (SAVandT)](https://discord.com/channels/456765861953536020/501410797092864020/770799311167815690). Deferring to comments from other sounds, we can set the fields as such:
- Game Sound Type: `world_ambient`
- Base Sound Volume: `1.0`
- Minimum Distance: `1.0`
- Maximum Distance: `150.0`
- Maximum AI Distance: `125.0` 
  - (actually `1.0`, but this comment was used for a radio song that was intended for PDAs only)

# 3. Using Hideout Furniture
This addon uses config files that specify the path to the sounds, the name of the station, and a radio frequency. This config file must be prefixed with `radio_` and placed in `configs/plugins/placeable_radio/`.

You can see the fields in `radio_base.ltx`, but I'll list them here for completeness:
- `name`: translation id of name of station (see st_radio_channels.xml in configs/text/eng)
- `program`: path to music
- `intermission`: path to adverts/intermissions (use `radio/_channel_2_session/` if you don't have custom ones)
- `frequency`: number ranging from 88-112
