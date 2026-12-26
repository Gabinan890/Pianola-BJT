---
title: "Pianola-BJT"
github: "https://github.com/Gabinan890/Pianola-BJT"
description: "A simple piano build with discrete component"
created_at: "2026-12-25"
total_time: "7h 10mm"
---
# December 25 and 26, 2026: I've built the prototype of my project

In the beginning I was thinking of doing a chess timer, but after some research I've seen that was too inefficient and expensive build a chess timer with discrete component but while I was trying to figure out the chess timer I've built an astable oscillator with two BJT NPN (BC547) and 2 ceramic capacitor, an astable oscillator is a circuit that generate an square wave signal and if you want to calculate the frequency of an astable oscillator you just need to take the reciprocal of `2ln(2)CR` were C is the capacitance of one of the capacitor and R is the resistance of the resistor on the base of one of the BJT (ATTENTION!! this formula works only if both capacitor and both resistor on the base of the BJT are ecqual!). And well actually it's not much difficult doing an astable oscillator but from the moment that doing an a chess timer was almost impossible I've tried to figure out what can I build so after having done some attempt on breadboard and doing some calculation I've done a fade-out circuit more specifically a button that don't simply open or close the circuit but close the circuit when pressed and open slowly the circuit when released it was very simple I've used just one capacitor and one BJT and all the formula tha I've needed was on the same formula for calculating the frequency on an astable oscillator.

Well I've combined the the fade-out circuit and the astable oscillator were the fade-out circuit just control the alimentation of the astable oscillator that generate a square wave signal, but using led was boring so I've used a passive buzzer that connected to the astable oscillator generate musical notes in base of the frequency and while the astable oscillator make the note de fade-out circuit make and effect of persistence instead of cut instantly the sound. I've choose for start my project two musical notes Do5 (523,25Hz) and Sol5 (783,99Hz) but cause the tollerance of my ceramic capacitor that instead of being 100nF mesure less more than 50nF so well using some resistor I've resolved the problem for making the note Sol5 but for the note Do5 I was too lazy but the fortune was with me the oscillator was less more than 1KHz very close to Do6 (1.046,50Hz), so I've obtained like 2 button that make one note (Sol5 and Do6) and my goal it's to reach at least 5 note.

<img src="foto/foto1.jpeg" width="500"> <img src="foto/foto2.jpeg" width="500">
<img src="foto/foto3.jpeg" width="500"> <img src="foto/foto4.jpeg" width="500">
<img src="foto/foto5.jpeg" width="500"> <img src="foto/foto6.jpeg" width="500">
<img src="foto/foto7.jpeg" width="500">

**Total time spent: 6h 50m**

# December 26, 2026: I've done the schematic of my circuit

I've done the schematic of my circuit my goal is to solder all in perfboard but first I will do other test on breadboard and actually in the next days I will try to replace my buzzer with a real speaker recycled from an old monitor.

<img src="foto/foto8.jpeg" width="600">

**Total time spent: 20m**
