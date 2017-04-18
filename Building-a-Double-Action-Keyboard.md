## Introduction
This article describes what a double action keyboard is and how it works. I also added few pictures of my double action keyboard. 

A double action keyboard has switches that have two physical positions (two steps). Each key has two different functions that can be accessed without pressing modifier keys. For example when pressing a key 
only one step down the keyboard sends to the computer the key code of a normal key like `KEY_A` and if the same key is 
pressed two steps down it sends the key code of a special character, like `ALTGR + KEY_9`.
 A double action switch works the same way as a double action button found on almost every digital camera, where the first step enables the autofocus and the second step triggers the shutter.

![](https://github.com/jlidauer/DAK/blob/master/photos/keyboard1.jpg)

## Construction of the double action switch
When I designed my double action keyboard my biggest challenge was to find switches with two states that are suitable for a keyboard, since I was not able to find any I had to build them myself. I came up with a design that uses normal Cherry MX  switches with some modifications. The idea is to solder a standard tactile push button upside down on the PCB below the modified Cherry MX switch as shown below.

<img src="https://github.com/jlidauer/DAK/blob/master/photos/construction.jpg" alt="alt text" width="400" >

I used brow Cherry switches which have an actuating force of 0.5 N and tactile push buttons which have an actuating force of 1.6 N, so the difference between the first and second state is significant.
I modified the Cherry MX switch so that the 'plunger' could actuate the second button. This was achieved by removing partly the centering 'pin' of the switch as shown in the picture. 

<img src="https://github.com/jlidauer/DAK/blob/master/photos/cherry_mx.jpg" alt="alt text" width="400" >

## Layout
My primary idea was to make the keyboard better for programming. A normal keyboard has up to 105 keys. I reduced the amount of keys to 66 physical keys, some of which are double action. When counting double action keys and the normal keys the total is 66 + 34 = 100 plus a 5-direction joystick, this equals to a traditional keyboard.  Because it has fewer physical keys the keyboard is smaller and more comfortable to use.

The arrangement of the keys is also very unusual. As shown in the picture enter, backspace, shift, delete and the arrow keys are all in the middle so they can be operated with both hands easily.
I included a number pad as second action keys to the keyboard. Keys in black are primary keys, keys in gray are secondary keys and keys in red are `FN` keys that can be accessed by pressing the key and the `FN` key simultaneously. 
In addition, the rows of the keyboard are not staggered, which makes typing easier.

<img src="https://github.com/jlidauer/DAK/blob/master/photos/layout.jpg" alt="alt text" width="600" >

## The building process
 I designed the PCB for the keyboard with Kicad and milled it with my cnc milling machine. As a controller I used a Teensy 3.2 since it had enough IO pins and it can be used as a usb keyboard controller easily.

The switches are connected to a 9 x 14 matrix where each row is pulled down with a pull down resistor and each column can be activated separately (set high) with the controller, that allows reading the states of all switches only by using 14+9 IO pins.

## Firmware
The double action keys have two different functions, so there are some challenges how the functions are triggered. I found that the best solution was to make the logic so that if a key is pressed two steps down the secondary function is triggered immediately as would on a normal keyboard, however the first action is a bit more tricky. If the key is pressed only one step the keyboard can't send the keypress immediately since it might be that the user is still going to press also the second step, that would lead to a situation where both actions are triggered instead of only one that was intended to be triggered. The solution is to make it so that the first action is triggered when the key is pressed one step and then released or when the first step is hold down for a longer period of time than defined in the program.

To recap if you want type the first action you have to press the key one step down and release it (this gives one character) or keep it pressed longer than the delay time (when you need many characters), if you want to type the second action you need to press the key two seps down faster than the delay time. 

The modifier keys are programmed so that they lock down when a 'normal' key is pressed while a modifier is hold down and released after the normal key is released, this makes shortcuts easier to press. If the modifiers would not lock down the modifiers would have to be kept pressed longer than the normal keys, because the normal key is sent after it has been released.

## Conclusion
After having used this keyboard for a while it has proven to be quite useful, since typing special character is so much easier than before, it is possible to type all special character without having to look at the keyboard at all. All in all I would say that the keyboard is better than the keyboard that I earlier used. Learning to type on a quite different layout has not been very hard.
 
I think that this kind of keyboard could be also very useful for such languages which have exceptionally many characters. 

More pictures of my keyboard can be found [here](https://github.com/jlidauer/DAK/tree/master/photos).