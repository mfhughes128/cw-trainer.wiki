This is a list of features that could be added to the trainer. Roughly in order of priority they are:
## Rework Morse libraries. ##
Currently the sketch uses separate libraries for sending Morse code and receiving it. These should be merged into a single library. The library should expect digital input and support audio and digital output to be compatible with the current application. A feature to add is 'side-tone' which will play a tone on the audio output when the input is key-down. A parameter will be added to enable/disable side-tone.

## Additional training mode ##
A new training mode to send short sentences in addition to sending random groups. Mode 6 has been reserved for this. The word groups and sentences in this article might be a useful place to start.  
    http://kb6nu.com/wp-content/uploads/2011/08/w0uce-method-for-teaching-cw.pdf  
Reply checking should be tolerant of spaces between characters.

## "On the fly" parameter adjustment ##
Use the buttons to adjust some session parameters without having to restart the session. For Koch mode, the up/down buttons could add or subtract characters from the training set while the left/right buttons increase or decrease the group size, (number of characters sent in a group). When a button is pressed, the display should briefly show the new value of the parameter and then should send a new string using the new parameters. These changes would not be stored to EEPROM.

## Two way serial operation ##
The sketch currently sends the decoded Morse out the debug port if the Arduino is connected to a PC via the USB. It would be interesting to make this two way - so a string entered on the debug console could be rendered in Morse by the Arduino. This would use the current Decoder mode.