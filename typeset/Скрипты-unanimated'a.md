[{Оригинал}](https://unanimated.github.io/ts/scripts-unanimated.htm)
# Скрипты unanimated'a

Подробное описание как правило дается в начале скрипта. Для скриптов с интерфейсом скриншота должно быть достаточно.

Написать о проблеме или ошибке можно сюда: `#irrational-typesetting-wizardry@irc.rizon.net`

*    [Список функций](https://unanimated.github.io/ts/scripts-functions-list.htm)
*    [Обновления / список изменений](https://unanimated.github.io/ts/script-updates.htm)
*    [Инструкции ко всем скриптам](https://unanimated.github.io/ts/scripts-manuals.htm)


## «Цикличные» скрипты

[Blur Cycle](https://unanimated.github.io/ts/blur_cycle.lua) v1.7 — добавляет `\blur0.6`, потом заменяет `0.6` на `0.8`, `1`, `1.2`, `1.5`, `2`, `3`, `4`, `5`, `0.4`, `0.5`, затем обратно на `0.6` и снова по кругу.  
[Border Cycle](https://unanimated.github.io/ts/border_cycle.lua) v1.7 — добавляет `\bord0`, потом заменяет `0` на `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, затем обратно на `0` и снова по кругу.  
[Shadow Cycle](https://unanimated.github.io/ts/shadow_cycle.lua) v1.7 — добавляет `\shad0`, потом заменяет `0` на `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, затем обратно на `0` и снова по кругу.  
[Alpha Cycle](https://unanimated.github.io/ts/alpha_cycle.lua) v1.7 — добавляет `\alpha&HFF&` , потом заменяет `FF` на 00, 30, 60, 80, A0, D0, затем обратно на `FF` и снова по кругу.

[Cycles](https://unanimated.github.io/ts/cycles.lua) v1.7 — Предыдущие четыре в одном скрипте + `\an`. (Удалите их и переназначьте клавиши.)

От этих скриптов больше всего пользы, когда они назначены клавишам. Значения можно менять.


## Скрипты-переключатели

[Italicize](https://unanimated.github.io/ts/macro-italicize.lua) v1.6 — добавляет или убирает курсив с учетом тегов и стилей.  
[Make Bold](https://unanimated.github.io/ts/macro-bold.lua) v1.6 — добавляет или убирает полужирность с учетом тегов и стилей.


## Скрипты с интерфейсом

[Script Cleanup](https://unanimated.github.io/ts/script_cleanup.lua) v3.1 — убирает комментарии и прочие ненужные вещи из выбранных строк.  
[Blur and Glow](https://unanimated.github.io/ts/blur-and-glow.lua) v2.4 — добавляет слои с размытием и/или свечением.  
[HYDRA](https://unanimated.github.io/ts/hydra.lua) v3.9 — добавляет теги, применяет трансформации и обладает рядом дополнительных функций.  
[Hyperdimensional Relocator](https://unanimated.github.io/ts/relocator.lua) v3.2 — все, что вы хотите делать с `\pos`, `\move`, `\org`, `\clip`, и даже больше.  
[Recalculator](https://unanimated.github.io/ts/recalculator.lua) v2.1 — пересчитывает значения выбранных тегов (складывает или умножает).    
[Colorize](https://unanimated.github.io/ts/colorize.lua) v4.2 — вытворяет с цветами все, что только можно.  
[Selectricks](https://unanimated.github.io/ts/selectrix.lua) v2.8 — выбирает и сортирует строки по набору критериев.  
[Multi-line Editor](https://unanimated.github.io/ts/multiedit.lua) v1.5 — позволяет редактировать несколько строк одновременно.  
[MultiCopy](https://unanimated.github.io/ts/multicopy.lua) v3.1 — копирует различные вещи из одного набора строк в другой.  
[Apply fade](https://unanimated.github.io/ts/apply_fade.lua) v3.8 — накладывает эффекты появления и исчезания, в том числе через прозрачность, динамическую трансформацию цвета и др.  
[ShiftCut](https://unanimated.github.io/ts/shiftcut.lua) v2.7 — для тайминга: может работать как пост-процессор и не только.  
[Unimportant](https://unanimated.github.io/ts/import.lua) v2.7 — все то, что не вошло в другие скрипты.  
[Time signs from timecodes](https://unanimated.github.io/ts/time_signs2.lua) v2.6 — делает тайминг надписей из тайм-кодов вида `{TS 5:36}`.  
[Change Capitalization](https://unanimated.github.io/ts/change_capitalization.lua) v1.8 — меняет регистр символов у отдельных слов или целых строк.


## Многофункциональные

[Masquerade](https://unanimated.github.io/ts/masquerade.lua) v2.3 — накладывает маски, двигает теги, задает выравнивание, mocha scale, alpha shift, добавляет альфа-тайминг, strikealpha  
[Copyfax This](https://unanimated.github.io/ts/fax_this.lua) v2.8 — накладывает `\fax`, копирует информацию о строке, теги, текст, `\clip`, цвета, делит строку по `\N`.  
[Modify Text](https://unanimated.github.io/ts/text_mod.lua) v1.1 — делает текст курсивным, полужирным, приводит все к верхнему регистру, добавляет `\an8`, `\q2`, хонорифики.


## Скрипты без интерфейса

[Line Breaker](https://unanimated.github.io/ts/nnn.lua) v2.2 — вставляет и перемещает переносы строк.  
[Join / Split](https://unanimated.github.io/ts/join-split.lua) v1.0 — делит или объединяет строки (и текст, и тайминг).  
[Snap](https://unanimated.github.io/ts/kfsnap.lua) v1.2 — привязка к ключкадру, как делает пост-процессор (но скрипт можно назначить на клавишу).  
[Re-Split](https://unanimated.github.io/ts/resplit.lua) v1.1 — переносит последнее слово в начало следующей или наоборот.


## Скрипты энкода и сборки

[Encode — Hardsub](https://unanimated.github.io/ts/enc-hsub.lua) v1.0 — накладывает субтитры целиком на все видео или его часть.  
[Multiplexer](https://unanimated.github.io/ts/mux.lua) v1.1 — собирает открытые субтитры, видео и разбивку на части в контейнер, подсчитывает контрольную сумму и делает патч для xdelta.


## Дополнительные

[Runemap](https://unanimated.github.io/ts/runemap.lua) v1.0 — таблица хираганы и катаканы; может преобразовывать ромадзи, катакану или хирагану в два других вида.  
[Backup Checker](https://unanimated.github.io/ts/backup.lua) v1.1 — делает резервные копии файла субтитров и позволяет сравнивать их с текущей версией.


## Скрипты с интерфейсом (устаревшие)

[Make Chapters](https://unanimated.github.io/ts/make_chapters.lua) v1.0 — [в Unimportant]  
[Convert Framerate](https://unanimated.github.io/ts/convert_fps.lua) v1.0 — [в Unimportant]  
[Turn fade into transform](https://unanimated.github.io/ts/fade_to_alpha.lua) v1.7 — [в Apply fade]  
[Back and Forth Transform](https://unanimated.github.io/ts/back_and_forth.lua) v1.0 — [улучшенная версия в HYDRA]  
[Show text letter by letter](https://unanimated.github.io/ts/ko.lua) v1.1 — [улучшенная версия в Apply fade]  
[Song Styler](https://unanimated.github.io/ts/song_styler.lua) v1.1 — [дублирует  HYDRA]  
[Add Mask](https://unanimated.github.io/ts/add_mask.lua) v1.5 — [в Masquerade]  
[Alpha Timer](https://unanimated.github.io/ts/alpha_time.lua) v1.1 — [в Masquerade]  
[Alignment](https://unanimated.github.io/ts/align.lua) v1.0 — [в HYDRA]  
[Add fax](https://unanimated.github.io/ts/add_fax.lua) v1.0 — [в HYDRA]  
[Bottom Alpha](https://unanimated.github.io/ts/bottom_alpha.lua) v1.1 — [в Blur and Glow]  
[Add Animated Transform](https://unanimated.github.io/ts/transform_stuff.lua) v1.0 — [в HYDRA]  
[Teleporter](https://unanimated.github.io/ts/teleporter.lua) v1.3 — [в Hyperdimensional Relocator]  
[Gradient Shifter](https://unanimated.github.io/ts/gradient_shifter.lua) v1.0 — [бесполезный клон Teleporter'а]  
[Copy Coordinates](https://unanimated.github.io/ts/copy-coordinates.lua) v1.2 — [в Hyperdimensional Relocator]  
[Position Adjuster](https://unanimated.github.io/ts/pos_adjust.lua) v1.2 — [в Hyperdimensional Relocator]  
[Multicolour](https://unanimated.github.io/ts/multicolour.lua) v1.0 — [в HYDRA]  
[Transform Alpha](https://unanimated.github.io/ts/transform_alpha.lua) v1.2 — [дублирует HYDRA и Apply fade]  
[Transform clip](https://unanimated.github.io/ts/transform_clip.lua) v1.3 — [в Hyperdimensional Relocator]  
[Add Scaling for Mocha](https://unanimated.github.io/ts/add_scaling.lua) v1.0 — [в Masquerade]  
[Add glow / Raise layer](https://unanimated.github.io/ts/glow.lua) v1.0 — [заменен Blur and Glow]  
[XY BorderShadow](https://unanimated.github.io/ts/xy_bordershadow.lua) v1.0 — [в HYDRA]


## Скрипты без интерфейса, включенные в другие (на случай, если захотите назначить их функции на горячие клавиши)

[Jump to Next](https://unanimated.github.io/ts/next.lua) v1.2 — [в Unimportant]  
[Duplicate and Shift](https://unanimated.github.io/ts/duplicate-shift.lua) v1.0 — то, что раньше было по нажатии Ctrl+D.  
[Time signs from timecodes](https://unanimated.github.io/ts/time_signs.lua)	v1.3 — [старая версия без интерфейса]  
[Multimove](https://unanimated.github.io/ts/multimove.lua) v1.1 — [в Hyperdimensional Relocator]  
[Shadow 3D Effect](https://unanimated.github.io/ts/shadow3D.lua) v1.0 — [в HYDRA]  
[Split by Linebreaks](https://unanimated.github.io/ts/split_by_linebreak.lua) v1.5 — [в CopyFax This]  
[StrikeAlpha](https://unanimated.github.io/ts/strikealpha.lua) v1.1 — [в Masquerade]  
[Copy Tags](https://unanimated.github.io/ts/copy_tags.lua) v1.0 — [в CopyFax This]  
[Convert clip to drawing](https://unanimated.github.io/ts/clip2drawing.lua) v1.2 — сохраняет позиционирование и другие теги, работает лучше [в HYDRA]  
[Clip to iclip](https://unanimated.github.io/ts/clip-iclip.lua) v1.0 — [в HYDRA]  
[Match fscy to fscx](https://unanimated.github.io/ts/fscx-fscy.lua)	v1.0 — [в HYDRA]  
[Add \an8](https://unanimated.github.io/ts/macro-8-an8.lua)	v1.2 — [в HYDRA и Masquerade]  
[Add \q2](https://unanimated.github.io/ts/macro-9-q2.lua) v1.2 — [в HYDRA и Masquerade]  
[Honorificslaughterhouse](https://unanimated.github.io/ts/honorifix.lua) v??? — [в Unimportant]

## Бесполезные

[Reset Style](https://unanimated.github.io/ts/reset_style.lua) v1.0 — открывает выпадающий список со стилями (используется с `\r`).  
[Reset-to-tags](https://unanimated.github.io/ts/reset2tags.lua) v1.0 — заменяет `\r<стиль>` на теги с параметрами этого стиля.  
[Rotated Shadow](https://unanimated.github.io/ts/frz2shad.lua) v1.0 — я даже не помню, что он делает.  
[ShadowyBorderx](https://unanimated.github.io/ts/shadowyborderx.lua) v1.1 — заменяет `\bord` на `\xbord\ybord` и то же самое для `\shad`.


## Какие скрипты мне нужны?

Редактору: MultiLine Editor, Line Breaker, Modify Text, MultiCopy, Selectricks, Script Cleanup — [в архиве](https://unanimated.github.io/ts/scripts-editor.zip)  
Таймеру: ShiftCut, Apply fade, Masquerade, Script Cleanup, Line Breaker, Split, Join, Snap — [в архиве](https://unanimated.github.io/ts/scripts-timer.zip)  
Оформителю: «Циклические», «С интерфейсом», CopyFax This, Masquerade — [в архиве](https://unanimated.github.io/ts/scripts-ts.zip)

Последнее обновление: 02.03.2014


[Старые версии](https://github.com/unanimated/unanimated.github.io/tree/master/ts/oldversions) скриптов, если они вам зачем-то нужны.  
Если у вас есть такие, которых тут нет, то отправьте их мне.



Интерфейсы:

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
