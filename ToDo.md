This is a list of features that could be added to the trainer. Roughly in order of priority they are:
## Short sentence training mode ##
A new training mode to send short sentences of three short words. Mode 6 has been reserved for this. The word groups and sentences in this article might be a useful place to start.  
    http://kb6nu.com/wp-content/uploads/2011/08/w0uce-method-for-teaching-cw.pdf  
After sending the sentence the program listens for a 'K' from the key input to go on to the next sentence. Any other character will repeat the sentence.

## Send strings from keyboard ##
Use the keyboard input from the original project to enter a character string for transmission. This is the complement of the Decode function. Keyboard input is displayed on the LCD as it is entered. The string is buffered until the Enter key and then the string is encoded and transmitted. The program will wait for a 'K' from the key input before blanking the display in preparation to accepting the next string. Any other character will retransmit the string.
 
## "On the fly" parameter adjustment ##
Use the buttons to adjust some session parameters without having to restart the session. For Koch mode, the up/down buttons could add or subtract characters from the training set while the left/right buttons increase or decrease the group size, (number of characters sent in a group). When a button is pressed, the display should briefly show the new value of the parameter and then should send a new string using the new parameters. These changes would not be stored to EEPROM.

