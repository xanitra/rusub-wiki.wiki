[{Оглавление}](./Unanimated:-00.-Оглавление-гайда-по-тайпсету)  [{Оригинал}](http://unanimated.github.io/ts/ts-moving.htm)
# Теги движения
There are several kinds of moving signs.
Ones that are moving in a constant linear fashion, ones that are accelerating/decelerating, and ones that do various other things - rotate, shake, etc.

Linear movement is simple. You use `\move(x1,y1, x2, y2)`.
Let's say you want that fish on the bottom right follow the kanji moving to the left.

![](https://unanimated.github.io/ts/move1.jpg)

First you use the Drag tool and position the fish in the first frame. Then you click the blue arrow that the other blue arrow is pointing at.
That switches from `\pos` to `\move`. Then you click on the right green arrow the other green arrow is pointing at. That gets you to the last frame of this fish.
That is assuming you've timed your fish correctly. If you haven't, then you're dumb, because what are you gonna do with a timeless fish? Anyway...
When on the last frame, you grab the circle that appeared over the square (on the fish's belly) and drag the fish to where it's supposed to have swum.

![](https://unanimated.github.io/ts/move2.jpg)

Like there^. You'll get a tag like this: `{\move(1195,650,1009,652,0,799)}<°)))><`
Now when you see the vertical coordinates are `650` and `652`, you did it wrong.
The fish is supposed to be swimming just horizontally, not up and down, so the coordinates have to be the same. So you'll correct whichever one is wrong.

The last 2 numbers are the start frame and end frame timecodes. They are useful if the movement occurs only over a part of the sign's duration.
For example if the fish changes its mind in the middle and stops swimming, the timecodes will be `0,400`.
If you're using the whole duration, then I suggest you remove those last 2 numbers once you've done the positioning,
since they tend to make the fish 'slow down' at the last frame. It may throw the positioning off a bit, so you'll correct it by typing,
because if you use the tool again, it will add those numbers again, and you'd be chasing your tail like... a fish? (or whatever animal does that, I dunno)
[As far as I can tell those last 2 numbers don't seem to cause any such issues in Aegisub 3.0. I got used to leaving them in and everything works fine.]

>2015 Note: Actually things will be wrong if you nuke them. (It's a bit complicated, but the sign on the first frame isn't really at "0".)

If the movement doesn't cover the whole duration of the sign, then whatever frame you click the square on sets the start time, 
and whatever frame you click the circle on sets the end time. Again you can adjust that by typing if needed.

> 2015 Note: In later versions, clicking isn't enough. You have to actually move it.

Speaking of Aegisub 3.0, here's a trick for making the movement precise [doesn't work in 2.1.9]:
First place the sign next to something that makes it easy to define the position precisely. For example make the fish's nose touch a corner of a letter.
Or you could overlay the fish's eye with the circle/period at the end of the moving text. Then go to the last frame and do the same there.
The point is to choose a reference point where you can easily tell it's positioned precisely the same on the last frame as on the first.
Then go back to first frame, switch to standard mode [above the drag tool on the left], and double click somewhere on the screen.
This will place the starting point of the fish there, while keeping the movement the same [keeping the distance and direction].
Then just click a few times until you get it positioned exactly where you need it.


Make sure to check the video once you're finished so that you don't end up like dickpants with the sign starting god knows where
and moving in the opposite direction than it was supposed to...

![](https://unanimated.github.io/ts/movejdp.jpg)

If you haven't done anything incredibly dumb like this, you'll still check if the fish is swimming at the right speed.
If it seems like it's getting closer to the kanji, then you change the ending X coordinate to higher value [ie. more to the right]. If fast then other way round.

OK, so... that was the easy part.
The trouble comes when the movement is not constant and linear. If that happens, you have several options.

1.   Quit fansubbing.
2.   `\an8`
3.   Ignore the inconsistencies and use linear movement even if it doesn't match.
4.   Use `\move` but split it into several phases to decrease the inconsistencies to minimum.
5.   Do it right, ie. frame by frame, either using a tracking software or by hand.

ad 1. Good Bye

ad 2. Nope. See point 1.

ad 3. This may be ok when the actual movement is not too far from a linear one and there won't be significant inconsistencies.
For example if the movement is generally linear but a bit twitchy. Otherwise this option would be pretty dumb.

ad 4. This is kind of the middle way. The more phases you split it into, the better it'll look, so it's just up to you and how much time you wanna spend on it.
This will mostly be useful for movement that is pretty much linear in direction, but accelerates/decelerates.
What you do is duplicate the line a few times, and time all the lines to make a sequence. So if it's 5 seconds, you can split into 5 lines,
and time them (in seconds) 00-01, 01-02, etc. In reality you will need like 2-3 segments per second to make it look somewhat decent.
Then you just use linear movement for each line, the next line always starting where the previous ended (or a little bit farther).

You'll get something like this:
```
Dialogue: 0,0:17:15.94,0:17:16.44,Default,,0000,0000,0000,,{\move(238,315,373,315)}text
Dialogue: 0,0:17:16.44,0:17:17.05,Default,,0000,0000,0000,,{\move(377,315,465,315)}text
Dialogue: 0,0:17:17.05,0:17:17.61,Default,,0000,0000,0000,,{\move(467,315,508,315)}text
Dialogue: 0,0:17:17.61,0:17:18.16,Default,,0000,0000,0000,,{\move(511,315,542,315)}text
Dialogue: 0,0:17:18.16,0:17:18.68,Default,,0000,0000,0000,,{\move(544,315,552,315)}text
```
> [Note: It's 2013. We don't do this shit anymore. Use mocha.]

ad 5a - using tracking software. We use this thing called Mocha, and we now have a guide for using it here.
At this point this is pretty much a must.

ad 5b - by hand. This should rarely be needed, but there are times when mocha fails.
Instead of splitting into just several segments and using `\move`, you'll split it into as many segments as there are frames for the sign,
and you'll be changing the `\pos` coordinates for each frame. As the japanese save on animation, often 2-3 consecutive frames are the same,
so sometimes you can have 2-3 frames per line instead of 1. If it's 2-3, then you'll need regular frame timing, if it's each frame,
you can time the 1st line to 1 frame, right click on the line and select "Duplicate and shift by 1 frame" [or Ctrl+D].
This way you'll be getting consecutive frames, each timed to 1 frame, which is exactly what you need.
[If each 2-3 frames are the same, you can still do ctrl+D and then "Join (keep first)" the lines that are the same.]
After that you go through all the frames and adjust position with the Drag tool.

The interesting thing is that while this method produces the best results, it's not even difficult. Pretty much all you need to be able to do
is time the lines and set `\pos`, which is really the very basics. The problem is that it's quite time consuming and somewhat tedious.


One more thing to cover is signs that rotate, expand etc. You could still do this frame by frame, but usually there's a better option.
You can use the `\t` tag, which allows you to apply gradual change for specific tags. How it works is described here.
If you need the sign to spin 360 degrees, you'll use `\t(\frz360)`. If you need it to spin twice, it's `\t(\frz720)`.
To spin and stop after 1 second it's `\t(0,1000,\frz360)`. To do the same but start spinning slowly and accelerate it's `\t(0,1000,3,\frz360)`.
So you have `\t(start time, end time, acceleration,\tag1\tag2\tag3...)` as explained in the link.
If you need it to rotate around a different point, you'll use `\org` for that (described in Aligning Signs).
You can combine this with `\move`, so it can be moving and spinning.

Other tags you can use with `\t` are `\fscx` `\fscy` `\fsp` `\fs` `\blur` and a few others, including colors. It doesn't work with everything, like `\pos` `\org` etc.
Experiment with this to find out what works well and what doesn't. You can use several tags at once.
You can achieve all kinds of things with the `\t` tag. The main downside is that if you use too much of it, playback will lag. And it can lag A LOT.

A few more related things wil be explained further. 