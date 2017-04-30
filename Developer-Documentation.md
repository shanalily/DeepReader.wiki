## Installing Developer Environment

### Linux
```
// install using https://poppler.freedesktop.org/
// install latest release, 0.52.0, and poppler encoding data
cd poppler-0.52.0
sudo apt-get install libfontconfig1-dev
sudo apt-get install libpoppler-dev
sudo apt-get install libpoppler-qt5-dev // creates a folder in usr/include/poppler which you need
.configure 
make
sudo make install

// Add these lines to the .pro file in your Qt project.
INCLUDEPATH += /usr/include/poppler/qt5
LIBS += -L/usr/lib -lpoppler-qt5
// I got these lines from https://doc.qt.io/archives/qq/qq27-poppler.html
// then #include <poppler-qt5.h> in main C++ file
```

### Mac OSX and Windows

Currently haven't been able to get a developer version working on these OS's.

First steps are installing Qt Creator https://www.qt.io/download/ and Poppler qt5 https://people.freedesktop.org/%7Eaacid/docs/qt5/

## General Rules and Guidelines

All modifications to the DeepReader code should follow the provided style guide.

Any derivative versions of DeepReader must follow the guidelines of the GPL license, and be distributed under it.

If you find a bug or have a contribution to make, please submit a pull request and we will review and merge it.

## Functionality Overview and Explanation

### Checking for good notes
`goodNotes()`
* Parses the current written notes, and checks there are enough based on the number of words on the page

`relevantNotes()`
* Checks the amount of "relevant" words in the notes based on similar unique, non-common words between the notes and words on the page

### Timer functionality
`on_actionStart_triggered()`
* Driver function to start a timer using QTimer

`setTimerDisplay()`
* Updates the timer display with current amount of time left