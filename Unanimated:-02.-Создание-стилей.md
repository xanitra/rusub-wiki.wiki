[{Оглавление}](./Unanimated:-00.-Оглавление-гайда-по-тайпсету)  [{Оригинал}](http://unanimated.github.io/ts/ts-styles.htm)

# Оформление: создание стилей  
Первое, что вы наверняка захотите сделать перед непосредственно оформлением, — задать парочку стилей. Для этого мы откроем «Менеджер стилей» / «Редактор стиля» (Styles Manager / Styles Editor). Он выглядит вот так:

![](http://unanimated.github.io/ts/styles.png)

Для начала вам необходим стандартный стиль (Default). Он будет использоваться для передачи речи персонажей. В первую очередь выберите шрифт. Этот шаг особенно важен: вам необходимо обеспечить читабельность стиля, который будет использоваться в каждой серии. Тут нужен шрифт приятный, легко читабельный, без всяческих лишних и ненужных декоративных элементов. Также шрифт должен содержать реальный курсив, иметь все необходимые знаки препинания [.,!?-—"«»] и букву Ё.  

Потом вы выставляете адекватный размер для шрифта. Тут смотрите на разрешение видео (чаще всего это 1280x720). Если вы релизите под 720p и под 480p, всё равно лучше пилить скрипты под 720p, ибо это позволит вам тайпить более точно. Нужный размер шрифта можно определить, взяв одну из самых длинных строк в вашем сабе и посмотреть, как она будет выглядеть с вашим размером шрифта. Она не должна быть слишком большой, например в 3 строки, но так же не должна быть слишком маленькой и из-за этого нечитаемой.  

В зависимости от выбранного шрифта также стоит посмотреть на **Bold** версию шрифта, потому что некоторые шрифты классно выглядят в **жирном** начертании, но убого в стандартном. Не используйте курсив в дефолтном стиле — это очень глупо. Так же не используйте подчеркивание и зачеркивание, ибо это еще глупее.  

Теперь поговорим о цветах:
* **Первичный цвет (Primary)**, очевидно, самый главный цвет. Я крайне рекомендую не ставить в дефолтный стиль что-то кроме стандартного белого. Если вам кажется что какой-то другой цвет будет выглядеть круто, то подумайте еще раз. Скорее всего вы не сможете читать его 20 минут кряду.  

* **Вторичный цвет (Secondary)** используется в основном для караоке, т. е. он почти бесполезен.  

* **Цвет контура (Outline)** задает цвет обводки. Опять же, для дефолтного стиля используйте черный или что-то темное.  

* **Цвет тени (Shadow)** тоже желательно ставить черным, потому что IRL вещи обычно не отбрасывают зеленую тень.

Under the colors you see boxes with zeroes where you can set transparency for each of the colors. 0 is fully visible, 255 is fully invisible. Clearly 0 for Primary (and secondary), possibly a low non-zero value for Outline, if you know what you're doing (but recommended 0), and something in the range of 120-200 for the shadow (still talking about default font), because shadow with no transparency will make you look like some retard who learned typesetting in Hadena.

In Aegisub 3.0 and later it looks like this when you click on the color:

![](http://unanimated.github.io/ts/aegicolour.png)

* **Transparency** is the black/white vertical slider and/or the "Alpha" box with the "200" on the right.  

* **Margins** are important as well. I don't suppose I have to explain why it's bad if the margins are either too small or too large. If you actually need that explained, give up on being a typesetter and save us the trouble of trying to teach you. Reasonable left\right margin for 720p is around 80-110, reasonable vertical margin (that means both top and bottom) is around 30.  

* **Alignment** is obviously 2 for the default subs. The other ones can be useful for OP/ED.  

* **Outline / border size**. For the default font, don't try to invent anything much, it has to be readable before anything else, so no ultra thin lines, and no crazy borders thicker than the main font. 1.5-2.5 will probably work fine, but it depends on the font etc.

* **Shadow distance**. For default font, I don't like using shadow at all, but if so, make it a low value (like 1 or even less) and a lot of transparency. Unlike all the previous values, border and shadow don't have to be whole numbers, so you can use something like 0.6.

* **Scaling**. If your font looks good but is too narrow or wide, you can adjust that here. And again, for the default font, don't do anything silly.

* **Rotation**. After 2 years of fansubbing I can safely say that you will never need this.

* **Spacing**. Increases spaces between letters, obviously. For default style, some low values like 0.5 may be helpful for some fonts.

* **Encoding**... is probably useful if you're making chinese subtitles. Which you're probably not. So whatever.

That takes care of the default font.

![](http://unanimated.github.io/ts/stylemngr.png)

You will certainly want to have more styles than just the default. You'll need a style for the OP and ED and probably for episode titles. You'll create them by simply clicking on New and then it's back to what we've just gone through... starting with a new name. For OP/ED you can divert from the default values much more - all the colors, border, shadow, size, scaling, spacing... are pretty much without limitation. For the episode title you'll obviously be picking something that resembles the original title on the screen.  

After that you can create as many styles as you want for whatever you need to typeset. Some people create one style for typesetting and then override everything with tags for each sign. I think that's pretty silly, gives you extra work, and swarms the script with unnecessary tags. I prefer to create a separate style at least for each font I'm gonna use, since it's a lot more convenient than changing the font with tags. And obviously if there are certain kinds of signs that are used repeatedly throughout the show, it's good to have a style for each of those.  

How many styles it's useful to have depends on the amount and type of signs in whatever you're typesetting. Sometimes you'll want 2 styles for the same font. For example one black and one white, or one with border and shadow and one without. If the episode has 20 signs with that font, 10 of them white and 10 black, I'll create 2 styles rather than having only a white one and using the `\c&H000000&` tag 10 times. To do that, you create one style, then click on Copy, change the name and the one thing you want different, like color. This can be used even for alignments. When you have the same kind of sign 10 times on the left and 10 times on the right, you can have 2 styles rather than typing `\an`? 10 times. After all switching styles is easy:

![](http://unanimated.github.io/ts/stylechange.png)

One last note. Pay attention to what fonts you're choosing. Remember each font has to be muxed into the mkv, so don't pick 10 MB fonts. Any font, even a fancy one, should be under 1 MB. The only exception is if you need to use kanji. From the list of fonts in Aegisub, avoid those that start with @, avoid those that have Adobe or MS in the name, as those are likely to be huge.
