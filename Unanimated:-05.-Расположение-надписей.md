[{Оглавление}](./Unanimated:-00.-Оглавление-гайда-по-тайпсету)  [{Оригинал}](http://unanimated.github.io/ts/ts-positioning.htm)
# Расположение надписей
Понять, насколько хорошо оформлена надпись, можно по нескольким признакам.  
Очевидные — цвет, размер шрифта, обводки и тени. Ну и сам шрифт, конечно же.  
Следом идет расположение этой надписи.  
Новички обычно думают, что добавленная надпись должна быть как можно ближе к оригинальной.  
Забудьте об этом, пожалуйста, потому что в 50% случаях это работать не будет.  
Особенно когда вы оформляете названия серий.  
Если надпись на экране находится в каком-то специфичном месте, то вы, конечно, захотите оформить её как можно ближе к оригиналу.  
Но в названиях серий обычно нет каких-то четких рамок расположения надписи. Так что не надо, жертвуя читаемостью, пытаться повторить оригинал вплоть до положения и ориентации.

Раньше я давал новичкам в качестве теста одну из серий Nichijou. Здесь приведены некоторые их работы.

![](http://unanimated.github.io/ts/mot1.jpg)

Кандзи чаще написаны сверху вниз, чем слева направо.  
Это прекрасно подходит для кандзи. Другим языкам же, наоборот, почти никогда не подходит.  
Так что не надо вот так поворачивать надпись в попытках повторить ориентацию японской надписи. Выглядит не очень, да и читать сложно.  

Вы может быть захотите сделать так: `M\No\Nt\Ni\Nv\Na\Nt\Ni\No\Nn`. Другими словами написать текст сверху вниз не поворачивая надпись. Ну... можете попробовать.  
Во-первых, обычно между буквами у вас будут гигантские пропуски. Даже если вы найдете шрифт, у которого нормальный межбуквенный интервал или сделаете каждую букву отдельно, то вы столкнетесь с другой проблемой. В отличии от английских (и русских) букв у кандзи почти всегда одинаковая ширина.  
Разница в ширине между M и i (или Ш и г) может быть в районе 500-1000%, в зависимости от шрифта.

Ах да, еще тут не хватает белой "тени".

![](http://unanimated.github.io/ts/mot2.jpg)

Вот тут расположение надписи довольно хорошее. Лучше пожертвовать размером шрифта и ориентацией, но сделать надпись хорошо читаемой и приятно выглядящей.  
Тень немного маловата и вся в «зубцах», но в целом неплохо. Только вместо этого шрифта надо было взять какой-нибудь с засечками.

![](http://unanimated.github.io/ts/mot3.jpg)

Можно сделать и как-нибудь так. Подобрать классный шрифт, увеличить размер, чтобы хорошо читалось и совпадало с кандзи. Потом выравнять положение к самой первой кандзи. Готово.

![](http://unanimated.github.io/ts/mot6.jpg)

Вы даже можете расположить надпись симметрично с другой стороны.  
Если вы все еще хотите сделать надпись сверху вниз, то лучше сделать вот так, чем поворачивать. Хотя, как я уже говорил, почти всегда лучше писать слева направо.  
Trying to split the text like this will rarely work well for a number of reasons, like the width inconsistency that you see here.

![](http://unanimated.github.io/ts/req1.jpg)

Another title. Here I think if the font was larger, to match the span on the kanji precisely, thicker, and placed a bit farther, it might actually not look too bad (putting aside the readability issue)...

![](http://unanimated.github.io/ts/req2.jpg)

...but clearly this works much better. It's aligned to the centre of the kanji, looks fine except for the font.

![](http://unanimated.github.io/ts/req3.jpg)

Here aligned to top, with a different font.  
There's never one "correct" place for typesets. Rather than following some rigid logic for where a sign should be, just make it "look good."  
It doesn't even necessarily have to be aligned with the original sign in any way.

![](http://unanimated.github.io/ts/nichi6.jpg)

Here it pretty much ignores the jp sign.  
Instead it's in the middle of the "background" area - the sky - where it doesn't interfere with the foreground.  
It's kind of where you'd put it in the first place, if the jp one wasn't there at all...  
pretty much the most natural place for a title on this screen, assuming the title is horizontal.

![](http://unanimated.github.io/ts/nichi7.jpg)

f the jp is in the middle, and you can't exactly fit the typeset in the middle as well, you may split it like this (if the words allow it).

![](http://unanimated.github.io/ts/nichi11.jpg)

This should be pretty obvious. You don't want the sign over Yukko's head, and you don't want it over the papers above either.  
The neutral green area is the most suitable place. If you split the title in 2 lines, you could put it in the large green area on the left.

![](http://unanimated.github.io/ts/principal.jpg)

Here you have 2 typesets and main dialogue, so first of all you want to avoid any of them overlapping.  
The title is where it is pretty much out of necessity. There's hardly any other place suitable for it.  
The office sign... many would try to fit it on the white board, along with the japanese.  
That can certainly be done, but you'll have to have really small font size and it'll still look cramped.  
So I put it above, and matched the width of the sign and thickness of the letters roughly.  
It looked too artificial without that shadow, so that was added to give it some sense of space, even though as a "shadow" it's illogical.

![](http://unanimated.github.io/ts/shino.jpg)

Here again trying to squeeze the Shino Labs on the signboard would be frustratingly difficult & just wouldn't look good no matter what.  
On an unrelated note, did you know sharks can fly?

Anyway...

One other option is to simply replace the jp sign with the English one.  
That will, however, only work well if the background is one solid color.  
Here's one where it will be simple enough:

![](http://unanimated.github.io/ts/drawsign1.jpg)

You'll be creating 2 layers. One will just draw a blue rectangle over the kanji.
The other will put the English text over it.  
Normally I make the actual sign first. Then I duplicate it and delete content.
Then paste this instead: `{\p1}m 0 0 l 100 0 100 100 0 100{\p0}` 
That's a basic square in drawing mode. Nuke border/shadow if present.  
Expand it using the scaling tool (`\fscx\fscy`) to the size needed to cover the kanji.
Add `\blur1` to make the edges softer to prevent them from being noticeable.  
Match the blue color and adjust layers so that text is on top of the rectangle.
The result will look like this:

![](http://unanimated.github.io/ts/drawsign2.jpg)

And just in case this was difficult to comprehend, here it's disassembled:

![](http://unanimated.github.io/ts/drawsign3.jpg)

You could create more complex shapes than a rectangle.  
More on drawing and other stuff in [this section](http://unanimated.github.io/ts/ts-advanced.htm).



...possibly more examples coming later...
