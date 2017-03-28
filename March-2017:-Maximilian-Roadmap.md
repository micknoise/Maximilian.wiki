### Repository management

* factor out core code to be included in "main" and "ofx" repositories.
* remove any binary files from the repository
* Is it possible to merge the "fish police" branch
* Using cmake would expedite inclusion in other libraries (eg Rapid-Mix)

### New features

* Apparently there is some code on gitorious with a less permissive license. Can we merge that, or include it as a submodule?
* Integrate biquad into maxi functions?

### MaxiLib aka maximJS

* What is the name of this library?
* Why are there two versions on CodeCircle?
* Integrate audio input into maxi functions.
* Is it possible to have the C++ and JS versions share a code base?
* Maxilib issues from [gitlab](http://gitlab.doc.gold.ac.uk/dclar011/maxi-js-emscripten/issues)

-------------------------

### Simon's notes on maximJs

#### Code consistency & syntax

##### maxiEnvelope, maxiEnv
- combine into a single object
- remove inconsistent implementation (eg. set methods for adsr but not others, trigger and release methods)
- attack, decay and release times as seconds not coefficients or milliseconds

##### maxiTimestretch
- use camel casing like the other objects

##### maxiPitchStretch
- This has bothered me for years. Please can we call it either maxiPitchTime or maxiShiftStretch ? Please ?

##### convert, maxiTools
- These feel like they should be static functions not methods

##### maxiDelay
- Currently uses milliseconds where all other objects are using seconds

#### Missing/broken Features

##### maxiSample
- Can’t access the length of the sample (returns undefined)
- Can’t access the current playback position
- I suggest copying maxiPitchStretch nomenclature 
setPosition, getPosition, getNormalisedPosition, getNumSamples
- Why load the sample from the audio context ? Is there a way to avoid this
- Strange behaviour when loading samples in both JS and C++
- Playback rate is affected by start and end points - this is pretty counterintuitive
- No start and end positions for playOnce
- .setSample - does this work ? does it take the file address ?
- Stereo samples. How is this handled ? Maybe we need a maxiStereoSample object ?

##### maxiPitchStretch, maxiTimestretch, maxiPitchShift
- No consistency of methods between these three objects.

###### MaxiPitchShift:

.play
.setSample

###### MaxiTimestretch:

.getNormalisedPosition
.getPosition
.play
.play2 - ???
.setPosition
.setSample

###### MaxiPitchStretch:

.getNormalisedPosition
.getPosition
.play
.setLoopEnd
.setLoopStart
.setPosition
.setSample

##### maxiGrainPlayer
Can we have a grainPlayer that takes the following arguments

- trigger
- grainDur
- rate
- pos

I always end up reconstructing this from the maxiGrain object which is annoying.

Ideally I would love an inheritable player class where I could write my own playback functions processing the sample with other maxiLib objects as well.

##### maxiMix
Is there any way around the vector double issue ?
Really weird that pan goes from 0 to 1 not -1 to 1

##### Reverb

##### Filters
The biquad filters don’t seem to work - let’s have Butterworth LPF, HPF and BPF 

### Go through issues here and on gitlab to find other bugs and feature requests