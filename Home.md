Here's how I converted the sheet music to tones played through a piezo buzzer or speaker on an Arduino:

![Axel F Sheet Music](https://raw.githubusercontent.com/nseidle/AxelF_DoorBell/master/HowTo/Axel%20F%20Music.png)

First, find the music you want to play. Keep it simple. You can only play one note at a time.

We need two things to make the sketch play this music: tone frequency and length of time to play the tone.

![Note Lengths](https://raw.githubusercontent.com/nseidle/AxelF_DoorBell/master/HowTo/Note%20Lengths.png)

I know almost nothing about piano or music notes so I had to use the above note lengths to figure out how long each note was. Then I translated the note lengths into a value.