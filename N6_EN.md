# N6: Bus stop sign

This Norm covers bus stop signs, commonly found at bus stops.

**[This norm includes examples.](https://github.com/pxnt/BTEN/wiki/N6_EN#examples)**

## 6.1: Bus stop sign

To erect a bus stop sign, follow these steps:
* Place three iron bars on top of one another.
* Place the a bus stop banner on top.

**Command for (German) bus stop banner** (works in 1.12, BTE's version): `/setblock ~ ~1 ~ minecraft:standing_banner 0 replace {BlockEntityTag:{Base:11,Patterns:[{Pattern:flo,Color:10},{Pattern:bs,Color:15},{Pattern:ts,Color:15},{Pattern:bo,Color:15},{Pattern:cbo,Color:15}]}}`    
If the server gets upgraded, use: `/setblock ~ ~1 ~ minecraft:standing_banner 0 replace {BlockEntityTag:{Patterns:[{Color:13,Pattern:"flo"},{Color:0,Pattern:"bs"},{Color:0,Pattern:"ts"},{Color:0,Pattern:"bo"},{Pattern:"cbo",Color:0}]}}`

Once placed, use middle click to get the item.

If you intend to add timetables:

* To add one timetable, replace the center iron bar with a banner representing the timetable.
* To add three timetables, replace the center iron bar with a banner facing diagonally, then add two banners at the back of the first, attached to the top iron bar.

**Timetable-Signs** must be created for each region individually, due to varying color schemes. I recommend using a [banner-generator](https://www.needcoolshoes.com/banner). Said generator will generate a command working in 1.12. If needed, this [alternative page](https://minecraft.tools/en/banner.php) will produce commands for both 1.12 and 1.13+.    
Generally speaking the basis is often a white background, with the frame pattern and the horizontal line in the same color.

# Examples

## 6.1

![](https://media.discordapp.net/attachments/702537093527765083/702592292925734922/n7.png)    
Bus stop signs with one, none and three timetables. The bus stop banner is slightly outdated, unlike the `/give` command above.

# Authors

Submission: `𝔇'𝔞𝔪𝔡𝔯𝔢 𝔗𝔬𝔪𝔞𝔱𝔬#0768 (572715030135439360)`    
Improvements to the bus stop banner: `Lugitaro#0719 (183966508681003011)`

# More information

This Norm is based on the German text by _𝔇'𝔞𝔪𝔡𝔯𝔢 𝔗𝔬𝔪𝔞𝔱𝔬_:

_Haltestellen_

_An einer Haltestelle ist ein Eisengitter, darüber meist Banner 1, wahlweise weitere Banner 1 an den Seiten des Eisengitters darüber angebracht (Hängt von der Haltestelle und der Positionierung von Fahrplänen ab); ansonsten ein weiteres Eisengitter. Darüber zwei Eisengitter und ein Banner 2.
Banner 1 soll Fahrpläne darstellen. Es setzt sich aus einem weißen Banner mit farbigem Rahmen sowie einem Querbalken in der Mitte zusammen (Bordure, Fess). Beides wird in der Farbe des Rahmens im echten Leben aufgetragen. Dies ist für die Öffi-Busse in Hameln-Bad Pyrmont Pink.
Banner 2 ist ein Haltestellensymbol und somit universell, auch von den Farben. Verwendet wird ein gelbes Banner mit einem grünen Blumenmuster, dazu einen weißen Rahmen und einen weißen Querbalken oben und unten (Green Flower Charge, White Chief, White Base, White Bordure)_