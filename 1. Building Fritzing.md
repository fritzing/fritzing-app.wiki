## Get the source code

The Fritzing code is available for download from the github repository.  Currently, the code lives at [https://github.com/fritzing/fritzing-app](https://github.com/fritzing/fritzing-app)

Clone it like so:

    git clone --recursive https://github.com/fritzing/fritzing-app.git

Once you have cloned the repository, and you want to get subsequent changes, Use `git pull origin master` to grab the latest changes. Alternatively, you can also grab the zipped source of the latest release from our [downloads page](http://fritzing.org/download/).

## Download and install Qt

Download and install the Qt open source edition from the [Qt software download page](http://qt-project.org/downloads). We are always trying to use the latest version of Qt. With Fritzing 0.9.0 we updated to Qt 5.2.1. We are not yet fully compatible to 5.3.

The online installer is the easiest route to go. In the installer, you need to pick the right version (5.2.1) and the compiler for your platform:

* **Windows**: select _5.2.1 > msvc2012 OpenGL_ (either 32bit or 64bit depending on your machine). MinGW is currently not supported, because we are using the Serial port library that comes with MSVS.

* **OSX**: select _5.2.1 > clang 64bit_

* **Linux**: select _5.2.1 > gcc_

You don't need the Android, iOS, etc packages, unless you want to experiment with that.
Alternatively, you can just get the bare Qt framework sources and compile it yourself.

## Set up your IDE

There are several IDEs that will work quite well, but the easiest route is to use [Qt Creator](http://qt-project.org/wiki/category:tools::qtcreator) which comes **bundled with the Qt SDK**, so you just installed it. It is configured to run Qt projects with one click. (Don't worry that Qt Creator itself is based on Qt 5.3 or higher, that's fine.)

Alternatives to Qt Creator include:

* **Windows**: [Microsoft Visual Studio](http://msdn.microsoft.com/en-us/vstudio/default.aspx) with the [Qt Visual Studio Integration](http://qt.nokia.com/downloads/visual-studio-add-in) (also see our Windows notes)

* **Mac**: Xcode (also see our Mac notes)

* **Linux**: KDevelop, or our command line build script


## Install dependencies

Fritzing depends on the [Boost C++ library](http://www.boost.org/). If this is not already installed on your system, [download the latest source version](http://www.boost.org/users/download/) (or use your package manager). Unzip it into the folder `fritzing-app/src/lib/boost_1_xx_0`.

On **Windows**, you might also need to install [Microsoft Visual Studio Express 2012](http://www.microsoft.com/en-us/download/details.aspx?id=34673) and this [Visual Studio update](http://www.microsoft.com/en-us/download/details.aspx?id=39305).

## Run

In Qt Creator, open the Fritzing project by navigating to the Fritzing source folder and select the `phoenix.pro` file. Then go to the **Projects** tab, and under **Run Settings**, add this in the field **Arguments**: 

    -f /path/to/fritzing-app/

This is required so that Fritzing can find all the parts, examples, and other data.

Lastly, press the **green play button** (green arrow) and Fritzing will compile.  It may take several minutes the first time you do this - watch the compile output to see the progress.

If it fails and you are on Windows, you might have to edit phoenix.pro to match the location of your Microsoft SDKs.
For the other IDEs, please look at the notes above.

If you later would like to run the compiled Fritzing from the command line or double-clicking the app icon, you either need to supply the -f argument, or copy the executable from the build folder to the source folder.

Have fun and feel free to bug us on the forums if you run into problems or do something cool. 