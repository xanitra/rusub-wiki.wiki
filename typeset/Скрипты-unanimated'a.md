[{Оригинал}](https://unanimated.github.io/ts/scripts-unanimated.htm)
# Скрипты unanimated'a

Detailed descriptions are usually at the top of the script. For the GUI ones, the images should be self-explanatory.

You can report problems/errors in #irrational-typesetting-wizardry@irc.rizon.net

*    [List of (almost) all functions here](https://unanimated.github.io/ts/scripts-functions-list.htm)
*    [Updates / changelog here](https://unanimated.github.io/ts/script-updates.htm)
*    [Manuals for all reanimated scripts](https://unanimated.github.io/ts/scripts-manuals.htm)


## Cycle" type scripts:

[Blur Cycle](https://unanimated.github.io/ts/blur_cycle.lua)	v1.7 - Adds \blur0.6, then cycles through 0.8, 1, 1.2, 1.5, 2, 3, 4, 5, 0.4, 0.5, back to 0.6.
[Border Cycle](https://unanimated.github.io/ts/border_cycle.lua)	v1.7 - Adds \bord0 to selected lines, then cycles through 1, 2, 3, 4, 5, 6, 7, 8, 9, back to 0
[Shadow Cycle](https://unanimated.github.io/ts/shadow_cycle.lua)	v1.7 - Adds \shad0 to selected lines, then cycles through 1, 2, 3, 4, 5, 6, 7, 8, 9, back to 0.
[Alpha Cycle](https://unanimated.github.io/ts/alpha_cycle.lua)	v1.7 - Adds \alpha&HFF& to selected lines, then cycles through 00, 30, 60, 80, A0, D0, FF

[Cycles](https://unanimated.github.io/ts/cycles.lua)
v1.7 - All of the above in one. (Delete the 4, and reassign hotkeys.) Also cycles \an.

[bind them to hotkeys to make them really efficient. sequences can be modified.]


## "On/Off" type scripts:

[Italicize](https://unanimated.github.io/ts/macro-italicize.lua)	v1.6 - italicizes or unitalicizes text [based on style and tags]
[Make Bold](https://unanimated.github.io/ts/macro-bold.lua)	v1.6 - switches between bold and regular [based on style and tags]


## Scripts with GUI - essential:

[Script Cleanup](https://unanimated.github.io/ts/script_cleanup.lua)	v3.1 - removes comments and other unneeded stuff from selected lines
[Blur and Glow](https://unanimated.github.io/ts/blur-and-glow.lua)	v2.4 - creates layers with blur and/or glow
[HYDRA](https://unanimated.github.io/ts/hydra.lua)	v3.9 - adds tags, does transforms, plus a bunch of special functions
[Hyperdimensional Relocator](https://unanimated.github.io/ts/relocator.lua)	v3.2 - anything you need to do with pos, move, org, clip, and then some
[Recalculator](https://unanimated.github.io/ts/recalculator.lua)	v2.1 - recalculates values of selected tags (multiply or add)
[Colorize](https://unanimated.github.io/ts/colorize.lua)	v4.2 - does all kinds of things with colours
[Selectricks](https://unanimated.github.io/ts/selectrix.lua)	v2.8 - selects and sorts lines based on a bunch of criteria
[Multi-line Editor](https://unanimated.github.io/ts/multiedit.lua)	v1.5 - allows you to edit multiple lines at once easily
[MultiCopy](https://unanimated.github.io/ts/multicopy.lua)	v3.1 - copy various things from multiple lines to other multiple lines
[Apply fade](https://unanimated.github.io/ts/apply_fade.lua)	v3.8 - does fades including alpha or colour transforms and more
[ShiftCut](https://unanimated.github.io/ts/shiftcut.lua)	v2.7 - does things with timing. TPP functions and more.
[Unimportant](https://unanimated.github.io/ts/import.lua)	v2.7 - does a shitload of things that didn't fit into other scripts
[Time signs from timecodes](https://unanimated.github.io/ts/time_signs2.lua)	v2.6 - times signs from timecodes like {TS 5:36}
[Change Capitalization](https://unanimated.github.io/ts/change_capitalization.lua)	v1.8 - lowercase, uppercase, capitalize lines or words


## Multifunctions:

[Masquerade](https://unanimated.github.io/ts/masquerade.lua)	v2.3 - mask, shift tags, alignment, mocha scale, alpha shift, alpha time, strikealpha
[Copyfax This](https://unanimated.github.io/ts/fax_this.lua)	v2.8 - fax, copy stuff, copy tags, copy text, copy clip, copy colours, split by \N
[Modify Text](https://unanimated.github.io/ts/text_mod.lua)	v1.1 - italicize, bold, capitalization, \an8, \q2, honorifix


## Scripts without GUI:

[Line Breaker](https://unanimated.github.io/ts/nnn.lua)	v2.2 - inserts and shifts linebreaks
[Join / Split](https://unanimated.github.io/ts/join-split.lua)	v1.0 - joins lines / split lines (both text and timing)
[Snap](https://unanimated.github.io/ts/kfsnap.lua)	v1.2 - snaps to keyframes like TPP (but you can hotkey it)
[Re-Split](https://unanimated.github.io/ts/resplit.lua)	v1.1 - moves the last word of the line to the start of the next, or the other way round


## Encoding/muxing scripts:

[Encode - Hardsub](https://unanimated.github.io/ts/enc-hsub.lua)	v1.0 - encodes and hardsubs, whole video or clip
[Multiplexer](https://unanimated.github.io/ts/mux.lua)	v1.1 - muxes loaded script + video, chapters, creates CRC + xdelta


## Extras:

[Runemap](https://unanimated.github.io/ts/runemap.lua)	v1.0 - A map of moonrunes
[Backup Checker](https://unanimated.github.io/ts/backup.lua)	v1.1 - lets you to make a backup of your script and compare new lines with the backup


## Scripts with GUI - obsolete:

[Make Chapters](https://unanimated.github.io/ts/make_chapters.lua)	v1.0 - [included in Unimportant]
[Convert Framerate](https://unanimated.github.io/ts/convert_fps.lua)	v1.0 - [included in Unimportant]
[Turn fade into transform](https://unanimated.github.io/ts/fade_to_alpha.lua)	v1.7 - [included in Apply fade]
[Back and Forth Transform](https://unanimated.github.io/ts/back_and_forth.lua)	v1.0 - [improved version included in HYDRA]
[Show text letter by letter](https://unanimated.github.io/ts/ko.lua)	v1.1 - [improved version included in Apply fade]
[Song Styler](https://unanimated.github.io/ts/song_styler.lua)	v1.1 - [not needed, covered by HYDRA]
[Add Mask](https://unanimated.github.io/ts/add_mask.lua)	v1.5 - [included in Masquerade]
[Alpha Timer](https://unanimated.github.io/ts/alpha_time.lua)	v1.1 - [included in Masquerade]
[Alignment](https://unanimated.github.io/ts/align.lua)	v1.0 - [included in HYDRA]
[Add fax](https://unanimated.github.io/ts/add_fax.lua)	v1.0 - [included in HYDRA]
[Bottom Alpha](https://unanimated.github.io/ts/bottom_alpha.lua)	v1.1 - [included in 'Blur and Glow']
[Add Animated Transform](https://unanimated.github.io/ts/transform_stuff.lua)	v1.0 - [included in HYDRA]
[Teleporter](https://unanimated.github.io/ts/teleporter.lua)	v1.3 - [merged into Hyperdimensional Relocator]
[Gradient Shifter](https://unanimated.github.io/ts/gradient_shifter.lua)	v1.0 - [a rather useless variation of Teleporter]
[Copy Coordinates](https://unanimated.github.io/ts/copy-coordinates.lua)	v1.2 - [merged into Hyperdimensional Relocator]
[Position Adjuster](https://unanimated.github.io/ts/pos_adjust.lua)	v1.2 - [merged into Hyperdimensional Relocator]
[Multicolour](https://unanimated.github.io/ts/multicolour.lua)	v1.0 - [included in HYDRA]
[Transform Alpha](https://unanimated.github.io/ts/transform_alpha.lua)	v1.2 - [covered by HYDRA and Apply fade]
[Transform clip](https://unanimated.github.io/ts/transform_clip.lua)	v1.3 - [merged into Hyperdimensional Relocator]
[Add Scaling for Mocha](https://unanimated.github.io/ts/add_scaling.lua)	v1.0 - [included in Masquerade]
[Add glow / Raise layer](https://unanimated.github.io/ts/glow.lua)	v1.0 - [replaced by 'Blur and Glow']
[XY BorderShadow](https://unanimated.github.io/ts/xy_bordershadow.lua)	v1.0 - [included in HYDRA]


## Without GUI (These are included in the bigger ones, but if you want quick, one-hotkey solutions...)

[Jump to Next](https://unanimated.github.io/ts/next.lua)	v1.2 - [included in Unimportant]
[Duplicate and Shift](https://unanimated.github.io/ts/duplicate-shift.lua)	v1.0 - the old ctrl+D function
[Time signs from timecodes](https://unanimated.github.io/ts/time_signs.lua)	v1.3 - [old version without GUI]
[Multimove](https://unanimated.github.io/ts/multimove.lua)	v1.1 - [included in Hyperdimensional Relocator]
[Shadow 3D Effect](https://unanimated.github.io/ts/shadow3D.lua)	v1.0 - [included in HYDRA]
[Split by Linebreaks](https://unanimated.github.io/ts/split_by_linebreak.lua)	v1.5 - [included in CopyFax This]
[StrikeAlpha](https://unanimated.github.io/ts/strikealpha.lua)	v1.1 - [included in Masquerade]
[Copy Tags](https://unanimated.github.io/ts/copy_tags.lua)	v1.0 - [included in CopyFax This]
[Convert clip to drawing](https://unanimated.github.io/ts/clip2drawing.lua)	v1.2 - keeps position & other tags, works better [included in HYDRA]
[Clip to iclip](https://unanimated.github.io/ts/clip-iclip.lua)	v1.0 - [included in HYDRA]
[Match fscy to fscx](https://unanimated.github.io/ts/fscx-fscy.lua)	v1.0 - [included in HYDRA]
[Add \an8](https://unanimated.github.io/ts/macro-8-an8.lua)	v1.2 - [included in HYDRA and Masquerade]
[Add \q2](https://unanimated.github.io/ts/macro-9-q2.lua)	v1.2 - [included in HYDRA and Masquerade]
[Honorificslaughterhouse](https://unanimated.github.io/ts/honorifix.lua)	v??? - [included in Unimportant]

Mostly useless...

[Reset Style](https://unanimated.github.io/ts/reset_style.lua)	v1.0 - use with \r to get a menu of styles to set
[Reset-to-tags](https://unanimated.github.io/ts/reset2tags.lua)	v1.0 - changes \r[style] to tags with the [style]'s properties
[Rotated Shadow](https://unanimated.github.io/ts/frz2shad.lua)	v1.0 - i don't even remember what this does
[ShadowyBorderx](https://unanimated.github.io/ts/shadowyborderx.lua)	v1.1 - changes \bord to \xbord \ybord and same with shad


Q: What scripts should I get?

Editors: MultiLine Editor, Line Breaker, Modify Text, MultiCopy, Selectricks, Script Cleanup - zipped](https://unanimated.github.io/ts/scripts-editor.zip)
Timers: ShiftCut, Apply fade, Masquerade, Script Cleanup, Line Breaker, Split, Join, Snap - zipped](https://unanimated.github.io/ts/scripts-timer.zip)
Typesetters: Cycle scripts, Scripts with GUI - essential, CopyFax This, Masquerade - zipped](https://unanimated.github.io/ts/scripts-ts.zip)

Last updated: 2014-03-02


Old Versions]() of scripts, if for whatever reason you need one.
If you happen to have any that I don't have anymore, link me.



Images for the GUIs:

![](https://unanimated.github.io/px/hydra.png)

![](https://unanimated.github.io/px/relocator.png)

![](https://unanimated.github.io/px/script-cleanup.png)

![](https://unanimated.github.io/px/colorize.png) ![](https://unanimated.github.io/px/apply-fade.png)

![](https://unanimated.github.io/px/recalculator.png) ![](https://unanimated.github.io/px/timesigns.png)

![](https://unanimated.github.io/px/blurandglow.png) ![](https://unanimated.github.io/px/selectrix.png)

![](https://unanimated.github.io/px/ShiftCut.png)

![](https://unanimated.github.io/px/copyfax.png)

![](https://unanimated.github.io/px/masquerade.png)

![](https://unanimated.github.io/px/change-capitalization.png)

![](https://unanimated.github.io/px/multieditor.png)

![](https://unanimated.github.io/px/enc-hs.png)

![](https://unanimated.github.io/px/multiplexer.png)

![](https://unanimated.github.io/px/unimportant.png)
