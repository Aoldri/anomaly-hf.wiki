Assumptions:
- You have a virtual piano sheet(s) you want to add
- You have this addon loaded (duh)

The process is simple:
1. Create a folder in `configs/plugins/playable_piano/sheets/<your choice>`
2. Put your sheets in that folder
3. Create a `.ltx` config file, and prefix with `sheet_`
4. Create sections for each sheet, filling in each field:
  - `sheet`: path to specific sheet
  - `tags`: associated tags for filtering, use the translation strings (see `\configs\plugins\playable_piano\tags`)
	- you can add more tags, but must provide your own translation files
	- if you want sorting of custom tags, see the above folder
  - `bpm`: tempo of autoplay
  - `transpose`: shifts in notes played, range from -12 to 12
	- useful for making otherwise impossible pieces easier to play

Comments
- [VPSheets](https://vpsheets.com/converter) is a handy website for converting MIDIs to the virtual piano format, though it will require some post-edits to make it play nice with the Portable Piano.
