
This is guide will show you how to configure the DAK firmware for your keyboard.
To use this firmware you need to install the Arduino IDE and the Teensyduino add-on.


### Key matrix
First you need to configure the IO pins of the controller. To do this open the 
project in the Arduino IDE and then click on `key_matrix.h`. This file describes 
how the keyboard (key matrix) is physically connected to the controller.

Set the number of ROWS and COLUMNS in your key matrix:
```C
#define ROWS 9
#define COLUMNS 14
```
Then set the IO pin numbers to their corresponding position in the key matrix. 
For example if the row 1 (R1) is connected to the pin `21` then define it in the following manner:
```C
#define R1 21
...
#define R9 12 

#define C1 11
...
#define C14 23
```
Once all pins are correctly defined add all rows and columns in order to the following arrays:
```C
const uint8_t ROW_PINS[] = {R1, R2, R3, R4, R5, R6, R7, R8, R9};
const uint8_t COLUMN_PINS[] = {C1, C2, C3, C4, C5, C6, C7, C8, C9, C10, C11, C12, C13, C14};
```
To change the IO-pins for the LEDs edit the following values:
```C
#define LED1 0  //CAPS LOCK
#define LED2 24 //FN LOCK
```

If you want to check that everything is configured correctly, you can uncomment the following line: 
```C
#define DEBUG_PRINT_STATES_ARRAY
```
This will print the states of the switches to the serialport. This feature is useful to make sure that all switches are working properly and the pins are corretly defined. Use only for debugging. To enable the serialport set in the IDE: _Tools -> USB type: -> Serial + Keyboard + Mouse + Joystic_

### Layout
To define the layout open `layout_XX.h` ([This image](https://github.com/jlidauer/DAK/blob/master/photos/layout.jpg) shows how it would look on a keyboard),
where XX is the language, currently there is only 
a Finnish layout, which is quite different from the US layout, so it is likely that you need to define
a new layout for your keyboard. To do that you can just edit the layout file or create a new one, if you are using 
a new file name, change in the `DAK.ino` file on the following line of code:
```C
#include "layout_FI.h"
//to
#include "[YOUR_NEW_FILE_NAME].h"
```

To set the FN keys edit the following values. The values represent the position of the switches in the key matrix. Currently there are two FN keys which are used to access the FN layer. If both FN keys are pressed simultaneously FN lock is enable/disabled.
```C
#define FN1_ROW 7
#define FN1_COL 3
#define FN2_ROW 7
#define FN2_COL 9
```

Each physical key has up to three layers, depending on the type of the key. Here are the key types explained:
```
SINGLE_ACTION             for "normal keys" with only one action + FN layer
SINGLE_ACTION_MODIFIER    for single action modifier keys, these keys lock down when other keys are pressed simultaneously
DOUBLE_ACTION             for double action keys which have irreversible functions e.g. normal characters
DOUBLE_ACTION_NO_DELAY    for double action keys which have reversible functions e.g. modifier keys, they do also lock down
```
Each physical key is individually defined. Every key has 2-3 functions, all functions consist of two parameters first defines the key code of the 'primary key' and the second defines the codes of the modifier keys. Here is a example how to define one key:
```C
#define C5R3  DOUBLE_ACTION,{KEY_F,KEY_9,KEY_6},{0,SHIFT,SHIFT},{4,3},{4,4}// ) &
```
Where:
- `C5R3` is the name of the key (can be anything)
- `DOUBLE_ACTION` is the type of the key (must be one of the four types described above)
- `KEY_F` is the __key code__ of the first layer
- `KEY_9` is the __key code__ of the second layer
- `KEY_6` is the __key code__ of the FN layer
- `0` is the modifier __key code__ for the first layer (`0` means that no modifier is pressed)
- `SHIFT` is the modifier __key code__ for the second layer
- `SHIFT` is the modifier __key code__ for the FN layer
- `{4,3}` are the indices in the key matrix of the first switch. __The first value defines the column and the second value the row. The indices can be calculated using the following formula:__ `index = [ROW or COLUMN number] - 1` 
- `{4,4}` are the indices in the key matrix of the second switch.
- `// ) &` are just comments to make life easier

The most important __key codes__ can be found [here](https://www.pjrc.com/teensy/td_keyboard.html), 
the complete list of __key codes__ (including multimedia keys) can be found [here, see lines 70-227](https://github.com/PaulStoffregen/cores/blob/master/teensy/keylayouts.h).

Modifier keys can be combined using the following syntax: for example CTRL + ALT + SHIFT = `MODIFIERKEY_CTRL | MODIFIERKEY_RIGHT_ALT | MODIFIER_SHIFT`. Normal keys cannot be combined.

After all keys are defined update the following value (amount of the keys you just defined):
```C
const int NUMBER_OF_KEYS = 69;
```

Then add all defined keys in a similar manner to the following array. The order the are added is irrelevant.
```C
struct Key keys[NUMBER_OF_KEYS] =
{
#ifndef DEBUG_PRINT_STATES_ARRAY //No keys are defined when debug mode is active.
{C1R1,  DEFAULT_VALUES},
{C5R3,  DEFAULT_VALUES},
...
...
{C8R6,  DEFAULT_VALUES}
#endif
};
```
Where for example `C5R3` is the name of the key defined earlier.

### Uploading
Now that all thing are configured, we can upload the program on the Teensy. 
To upload the code connect the Teensy to the computer and then go `Tools->Board:` and choose 
your board. After that open `Tools->USB Type:` and choose `Keyboard`. Then just hit the 
upload button in the upper left corner and the code should be compiled and sent to the controller.

Now should your keyboard controller be ready for use.
