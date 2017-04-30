## Installing Developer Environment

### Linux
~~~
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
~~~

### Mac OSX and Windows

## General Rules and Guidelines

All modifications to the DeepReader code should follow the provided style guide. 

If you find a bug or have a contribution to make, please submit a pull request and we will merge it. 