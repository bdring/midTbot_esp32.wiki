Here are a few tips to tune the pen lift timing. 

If the pen lifts too slowly, you might get excessive bleed into the paper. If the pen is not fully lifted before the pen does a move, you might get a little streak.

First: consider a different pen. 

Test the pen on the paper, some pens flow too much for the paper. If you are getting bleeding, consider a better pen.

How the Z works.

The midTbot uses a servo for the Z. Unlike stepper motors, Grbl does not directly control the acceleration and speed of the servo. It tells the servo where to go and the servo goes as fast as it can to get there. Internally uses a virtual Z axis with a speed and acceleration. It tells the servo about 20 times a second where to go.