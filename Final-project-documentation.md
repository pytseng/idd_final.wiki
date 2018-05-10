## The design point of view

<p> Millions of people every year in the world go to concerts to listen to their favorite music and artists. The primary way of interacting with the music and artists is by singing along with their favorite songs and occasionally dancing, however, it is pretty limited to these two things. What if there was a way that we could increase the amount of interaction that a person has with the music and enhance their experience at the same time?<p> 

<p> We initially wanted to create a Music Mask that lights up with LEDs and other lighting devices along with the ambient music. When creating the mask, however, we quickly discovered that it as difficult to manipulate the led strips around the natural curves of a human face. Due to this, our mask did not appear to have any particular design and looked like we had just glued on a series of led strips to a plastic face. To remedy this, we decided to continue to implement our original idea, but this time, on a hat instead of a mask.<p>

<p>The way that the led-music interaction will be done is by listening to the surrounding sound using a microphone, using a series of if statements to identify whether or not the sound reaches a particular decibel threshold, and then executing the function within the threshold that it reaches. For example, if the song is very slow and quiet, the mask will exert a calm and soothing pattern and color of lights. If, however, the music is load and erratic, the mask will rapidly change colors and patterns.<p>

## Verplank diagram
![Verplank Diagram](https://github.com/pytseng/idd_final/blob/master/Verplank.jpg?raw=true)


## Paper prototype
It begins with an embarrassing looking paper prototype
![paper01](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_paper01.JPG?raw=true)


After trimmed
![Paper Prototype](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_paper02.jpg?raw=true)
[Demo](https://youtu.be/pMI32MpU2oc)

Print mask 
(There might be rotation issue on the image due to Github's lack of rotation tag in upload)
![mask01](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto01.JPG)
![mask02](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto02.JPG)
![mask03](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto03.JPG)

Red version
![red01](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto_red01.JPG)
![red02](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto_red02.JPG)

Add lighting
![mask_proto_light_front](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto_light_front.JPG)
![mask_proto_light_side](https://github.com/pytseng/idd_final/blob/add_report_images/img/mask_proto_light_side.JPG)




## State diagrams
![State Diagram](https://github.com/pytseng/idd_final/blob/master/StateDiagram.png)

## Project code
[Github Repo](https://github.com/pytseng/idd_final)

## Final output & videos
Final output:
A sound reactive hat with 3 modes of lighting patterns that brings you vibes from New York, Miami, and Ibiza.
The detection system is built in with adjusters to calibrate background noise and circuit resistant fluctuation.

![hat_front](https://github.com/pytseng/idd_final/blob/add_report_images/img/hat_front.jpg?raw=true)
![hat_side](https://github.com/pytseng/idd_final/blob/add_report_images/img/hat_side.jpg?raw=true)

* [Sound reactive lighting test out](https://youtu.be/PTy7u-GGBC0)
* [Sound reactive hat demo](https://youtu.be/NMD_e0UjVvQ)
* [Scenario demo](https://youtu.be/OYzlWP6xA_Q)

The sound reactive hat is for everyone, at every age that triggers your music cells.
![Mor](https://github.com/pytseng/idd_final/blob/add_report_images/img/Mor.jpg?raw=true)
