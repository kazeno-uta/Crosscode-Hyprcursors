# CrossCursors

Hi ! Lea !

Here is a hyprcursor theme inspired by the cursor theme in CrossCode.
Most of the cursors are taken from the game files, but some are adapted to fit my needs.
All types of cursors are not covered, but i have yet to run in a cursor type not covered.

## install 
Extract `crosscursors.tar.gz` in `~/.local/share/icons` or `~/.icons`

### Temporary activation
`hyprctl setcursor crosscursors <cursor-size>` 

### Permanent setup
- Using hyprland :
in `~/.config/hypr/hyprland.lua` add the following environment variables :
```lua
hl.env("XCURSOR_SIZE", "<size>")
hl.env("HYPRCURSOR_SIZE", "<size>")
hl.env("hyprcursor_theme", "crosscursors")
```

- other DE/TWM
sorry idk ...

Bye ! Thanks !
:LeaHappy:
