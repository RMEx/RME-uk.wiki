> First of all, I want to apologize in regards of this first tutorial's lack of imagination (shamefully plagiarized from the Event Extender). However, for those who don't know the former tutorial and in the goal to rewrite it completely, we thought that speaking about pictures in RME was a good thing :).

## Creating basic gauges
There are many ways to create gauges. Here we will only speak about on these way: the one which consists in modifying the picture's width (or the height for a vertical gauge).
In classical *Event Making*, this kind of thing is usually tremendously long because we are not able to modify a picture's zoom depending on variables. So, usually, makers are doing one hundred of conditions (one per percentage).. RME adds commands to modify `zoom_x` (horizontal) and `zoom_y` (vertical). As these commands are script's calls, we can pass them (local or standard) variables as argument, without any problems !

### Pictures used
We will use two pictures to represent a gauge:

![jauge_content](http://www.biloucorp.com/BCW/Nuki/RME/jaugeA.png)

and ![jauge_bg](http://www.biloucorp.com/BCW/Nuki/RME/jaugeB.png)

The first one represents the gauge's content (it will shrink depending on health points). The second one represents the gauge's background (it will always keep the same width).
Once overlayed, these pictures will result in something like that:

![jauge_content](http://www.biloucorp.com/BCW/Nuki/RME/jaugeFull.png)

### A parallel process
As of many systems, all start with an event in parallel process. Let's see how it looks like:
```
Display the backgrond on picture n°1
Display the content on picture n°2
Loop
   Wait 1 frame
   Computes the health points' percentage
	 Modify the picture's zoom_x depending on health points' percentage
End_Loop
```
Really simple, isn't it ? At event's start, pictures are initialized. Then comes a loop in which the `Wait 1 frame`'s instruction allows to avoid lags. Instead of using a loop, we could have initialized and displayed pictures on the first event's page, setting some condition to then always switch on the event's second page where the health points' computation and the pictures' modification are done. But using this solution means having two pages executed in parallel processus (unlike one) and being less efficient (loops are always processing faster than event in parallel process).

#### Computing the health points' percentage
Before computing the percentage, we need to consider the values that we will need. In our case, our gauge will display healthpoints of the hero n°1. In order to do that, we will need to know its health points (thanks to the command `actor_hp(ID)`) and its maximal health points (thanks to the command `actor_hp_max(ID)`).

The percentage computation can be done manually: `(actor_hp(1) / actor_hp_max(1)) * 100`. However, RME provides a command to directly computes a percentage. The command is `percent(value, max)`. In our case, the health points' percentage is gotten like that: `percent(actor_hp(1), actor_hp_max(1))`.

> We could have used variables to store both `actor_hp` and `actor_hp_max`, but there I don't think that it is needed: the code is pretty clear.

Let's resume what our event looks like for the moment:

![Event code](http://www.biloucorp.com/BCW/Nuki/RME/codeJaugeA.png)

Or if you want to add "more" events' commands and not using a temporary variable to store the percentage:

![Event code](http://www.biloucorp.com/BCW/Nuki/RME/codeJaugeB.png)

Here is the result:

![Render](http://www.biloucorp.com/BCW/Nuki/RME/renderJauge.gif)

### Maps' events use
It is possible to use [maps' events](https://github.com/RMEx/RME-uk/wiki/Maps-related-events) to build gauges in a more automatic way, giving us the opportunity to avoid repeating events on each map where gauge's display is needed (and also to be less greedy than common events in parallel process). For instance, in a script located under RME's ones, you can create a blanck script named "Map Events" in which you can write:
```ruby
map_onload(5, 6, 7, 8, 9, 39){
  picture_show(1, "jaugeB", 10, 10) # Displaying the gauge's background
  picture_show(2, "jaugeA", 10, 10) # Displaying the gauge's content
}

map_onprogress(5, 6, 7, 8, 9, 39){
  # Gauge's percentage modification
  picture_zoom_x(2, percent(actor_hp(1), actor_max_hp(1)))
}
```

This allows us to activate gauges on maps: 5, 6, 7, 8, 9 and 39 ;).

## Playing with coulours
We have seen how to easily create a simple gauge. What we suggest you now is to see how to make a gauge which starts green and goes redder when the hero n°1 has less and less health points. We will play with the gauge's tone thanks to the command `picture_tone` (and the command `tone(r, v, b, a)` to create a tone).
Firstly, the gauge's content is black and white in order for the tone to be applied (the background can stay the same way as it is). We will use ![Render](http://www.biloucorp.com/BCW/Nuki/RME/jaugeNB.png) as gauge's content.

### Tones principle
A tone, as defined in RGSS, is parameterised by a red, green, blue and grey (grey is optionnal and has a default value, we won't use gray here). Each tones' value can go from `-255` to `255` (excepting for the gray value which can only go from `0` to `255`). Typically, a picture on which we apply the tone: `tone(0, 0, 0)` (gray equals 0 by default), won't change.

### General principle
In order to specify the good colour for our tone, we need that the green value equals the health points' percentage, and that the red value equals its maximum (here, `255`) minus the health points' percentage. However, as told previously, tones won't go from `0` to `100` (like zooms) but from `0` to `255` (we won't have to use negative integers here). So we have to apply a cross multiplacation to get the green and red value. RME provides the command `apply_percent(percentage, max)`, which converts a percentage into a value compared to a maximum.
Therefore, green value equals `apply_percent(pourcentage, 255)` and the red value equals `255 - apply_percent(pourcentage, 255)`. If the hero is at full life, green will equal `255` and red `255-255`, so `0`. If the hero is dead, green will equal `0` and red `255`.
Required computations are:
```ruby
percent = percent(actor_hp(1), actor_max_hp(1)) # We compute health points' percentage
green_value = apply_percent(pourcent, 255) # We apply this percentage to 255, which gives the green value
valeur_rouge = 255 - valeur_vert # The red value equals 255 minus the green value
picture_zoom_x(2, pourcent) # Zoom modification
picture_tone(2, tone(valeur_rouge, valeur_vert, 0)) # Tone's modification !
```
Which gives:

![Code évènementiel](http://www.biloucorp.com/BCW/Nuki/RME/codeJaugeC.png)

and here is what it looks like:

![Rendu](http://www.biloucorp.com/BCW/Nuki/RME/renderJauge2.gif)

## Conclusion
This tutorial covers certain notions of argumens' passing and proves the inherited flexibility (from the Event Extender) of RME about pictures' processing. We are suggesting you to reproduce theses gauges without RME (or the Event Extender) as an exercise to see how much it is really painful.
With a bit of originality and using what RME provides for pictures' processing, you are able to make dynamical things. Something like... this, for instance:

![Render](http://www.biloucorp.com/BCW/Nuki/RME/renderJauge34.gif)

(It is supposed to shake !!! but the gif does not render it really well :D)
