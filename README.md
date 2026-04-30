# embadded-systems-HW
a circular buffer concept using c language
This program is simple implementation of Circular Buffer in C language.

I create structure that contain array (buffer), and variables: head, tail, and count.
Head is used for writing data, and tail is used for reading data.
Count is used to know how many elements inside buffer.
First, I initialize buffer and set all values to zero.
Then, I make functions:
 isFull : check if buffer is full
 isEmpty : check if buffer is empty
 writeBuffer : add character to buffer
 readBuffer : remove character from buffer
We use modulo (%) to make circular movement, so when index reach end, it go back to beginning.

In main function:
User enter buffer size, then enter his name.
Program add string "CE-ESY" to the name.
After that, program write each character to buffer.
Then, program read all data from buffer and print it on screen
At end, we free memory.
This program show how circular buffer work and how we handle overflow and underflow.
