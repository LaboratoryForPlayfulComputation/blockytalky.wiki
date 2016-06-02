### Vocabularly  
**Q. What do you mean by "BTU"?**  
**A.** BTU stands for BlockyTalky unit and it is a general term for any device running BlockyTalky on it. There are two kinds of BTUs: synths and sensor units.

**Q. What do you mean by "synth"?**  
**A.** The basic definition of a synthesizer is simply an electronic musical instrument. In BlockyTalky world, a synth is a BTU that is capable of playing music.  

**Q. What do you mean by "sensor unit"?**  
**A.** A BlockyTalky sensor unit is a BTU with the BrickPi shield attached that has sensor support.  

### Hardware    
**Q. How do I change the name of my BTU?**  
**A.** Eject the SD card from your pi, insert it into your computer and find the file `hostname.txt` in the `coder_settings` folder. Whatever you write in that file will be the new name of your BTU.  

### BlockyTalky programs  
**Q. How do I run my BlockyTalky program?**  
**A.** In the browser click the `Upload` button to upload your program to the BTU, then click the `Run` button to tell BlockyTalky to execute your code.  

**Q. How can I save my BlockyTalky code?**  
**A.** Under "More options" click "Save code to computer". You'll end up with an XML file storing your program.  

**Q. How can I upload a saved BlockyTalky program?**  
**A.** Under "More options" click "Load code from computer". Select any saved BlockyTalky XML file.  

### BlockyTalky syntax  
**Q. How can I change the octave of my note?**  
**A.** It varies based on which method you are using to play notes. 
  * If you are using pitches, i.e. `play C` or `play A`, then by default the middle octave is `4`. `play C` is the same as `play C4`. So, if you want to play an octave higher than middle C you would write `play C5` and if you want to play an octave lower you write `play C3`.  
  * If you are using the finger number system then instead of using integers to change octaves, you use `H` to designate "higher" and `L` to designate "lower". So if you want to `play 1` an octave lower you would write `play L1`, to play higher you write `play H1`. You can go down and up a maximum of 3 octaves, you do this by writing `play LLL1` and `play HHH1`
  * If you are using MIDI, then just enter the correct value for the note and octave you want to play. Here is a nice reference page. On here octave 5 corresponds to our middle octave [http://www.electronics.dit.ie/staff/tscarff/Music_technology/midi/midi_note_numbers_for_octaves.htm](http://www.electronics.dit.ie/staff/tscarff/Music_technology/midi/midi_note_numbers_for_octaves.htm)  

**Q. Why can't I cue two motifs at the same time?**  
**A.** This was an intentional BlockyTalky design choice to encourage users to learn about distributed systems, networking, and synchronization. In order to play two motifs at the same time, you need to run each motif simultaneously on two separate synths. The only way to play more than one sound at the same time is to use the `play chord` block.  

### Common Errors  
**Q. When I try to run my code I get an "System Error: No Motif Named: ______". What does this mean?**  
**A.** Currently, this is a sort of a "catch all" error. It is possible that you are trying to cue/loop a motif that you have not defined yet. OR maybe you have defined the motif, but there is an error within it.
