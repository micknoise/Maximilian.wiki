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

### Simon's notes

#### Code consistency & syntax

* maxiEnvelope, maxiEnv
- combine into a single object
- remove inconsistent implementation (eg. set methods for adsr but not others, trigger and release methods)
- attack, decay and release times as seconds not coefficients or milliseconds



### Go through issues here and on gitlab to find other bugs and feature requests