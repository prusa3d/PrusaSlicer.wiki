Following pieces are required to compile the Slic3r Prusa Edition from sources:
* git for pulling the sources from the repository (https://git-scm.com/download/win)
* Perl distribution (http://strawberryperl.com/ or compiled from sources https://www.perl.org/, or our binary distribution)
* boost library http://www.boost.org/
* Intel Thread Building Blocks https://www.threadingbuildingblocks.org/
* A working C++ compiler (minGW bundled with Strawberry Perl or Visual Studio Community 2013)

The Slic3r Prusa Edition is configured to link boost and Intel Thread Building blocks statically on Windows by default as this produces a more compact code and the static linking makes the binary distribution easier.

The recommended way to compile Slic3r Prusa Edition on MS Windows is to use the Visual Studio Community 2013 free compiler and debugger suite together with our pre-compiled Perl distribution, pre-compiled Intel Thread Building Blocks and the stock pre-compiled boost library. One can also compile Slic3r PE with the Strawberry Perl distribution and its bundled MinGW compiler suite, but the latest Strawberry Perl 64bit distributions have a flawed C++ exception handling [alexrj#3561](https://github.com/alexrj/Slic3r/issues/3561), and Slic3r runs around 10% percent faster when compiled with Visual Studio. Also the Visual Studio has a superb debugger, which will be important for those willing to join the development.

# Compile using a free Visual Studio Community 2013

One may compile the Perl interpreter and all the dependencies using the free Visual Studio Community 2013, though there are many rough edges and obstacles along the way.

To make your life easier, we have prepared a binary Perl distribution with all the dependent GUI and non-GUI modules pre-compiled. Just unpack one of the wperl zips into c:\
* 32 bit, release mode [wperl32-5.24.0-2017-03-06.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=wperl32-5.24.0-2017-03-06.7z)
* 64 bit, release mode [wperl64-5.24.0-2017-03-06.7z](https://dl.bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/wperl64-5.24.0-2017-03-06.7z)
* 64 bit, release mode [wperl64d-5.24.0-2017-03-06.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=wperl64d-5.24.0-2017-03-06.7z)

You can then start C:\wperlXX\cmdline.lnk to get a Windows command line with a Perl interpreter, CPAN and CPANM preconfigured, and with the wxWidgets installed.

To compile Slic3r, you will have to install [Visual Studio Community 2013](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-community-vs), Intel Thread Building Blocks and boost libraries.

It is recommended to get the pre-compiled boost library. Start the self-extracting archive and let it extract to the default location, which is c:\local
* [boost_1_63_0-msvc-12.0-32.exe](https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-12.0-32.exe/download)
* [boost_1_63_0-msvc-12.0-64.exe](https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-12.0-64.exe/download)

You will also need the pre-compiled Intel Thread Building Blocks. We have prepared a binary distribution pre-compiled for static linking. Get it here [tbb-2017_U5.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=tbb-2017_U5.7z) and extract it to c:\local as well.

To compile Slic3r Prusa Edition with all the above mentioned components installed, just open the command line by starting
C:\wperlXX\cmdline.lnk, pull the sources from git, compile and enjoy.

```
cd c:\local
git clone git://github.com/prusa3d/Slic3r
cd Slic3r
perl Build.PL
perl slic3r.pl
```

# Installing a Perl for Windows

You can choose between Citrus Perl or Strawberry Perl. Either will do. They include MinGW which faciliates installing additional Perl modules.

Citrus Perl installs cleanly into a standalone folder and won't touch the Windows system in any ways. MinGW is downloaded separately (though automatically). At the time of writing, 3D preview won't work with Citrus Perl on 64-bit Windows because its MinGW lacks FreeGLUT.

Strawberry Perl comes with the MinGW packaged in an MSI installer, and touch the environment variable such that integrates itself into the Windows shell. Side by side installation of different versions would be difficult if not impossible.

At the time of writing we recommend Strawberry Perl 5.18 as it currently avoids a [known bug](https://github.com/alexrj/Slic3r/issues/3561) in Slic3r on 64-bit systems.

## Strawberry Perl
* Download a copy from http://strawberryperl.com/ Select version 5.18.
* Install it, following the on screen instruction. Basically that means keep clicking Next.
* Now your command prompt is loaded with Perl. You start the command prompt with...
  * In the Start Menu, `All Programs`, then `Accessories`, finally `Command Prompt`
  * Press `Win+R`, type `cmd`, then Enter.
  * For Vista/Windows 7: open the Start menu, type `cmd` in the search box, then Enter.

Now continue with installing the dependencies section.

## Citrus Perl
* Download CitrusPerl **5.14** (preferred over 5.12) from http://www.citrusperl.com/download.html
* Extract the zip to a folder. Choose a reasonable place, like `C:\dev\CitrusPerl`, as you won't be able to move it after the installation.
* Run citrusutils.exe in `C:\dev\CitrusPerl\bin`
* A window called citrusutils will be opened.
  * Click the "Set GCC" button to set the GCC compiler.
  * Select "Download the binary MinGW distribution used to build this Perl" and click Ok. It will now start downloading the compiler.
  * Select the Folder where you would like to install the compiler and click Ok. (You could ask it to extract to C:\dev\CitrusPerl too)
  * You can now close the citrusperl utilities.
* Run `citrusterm.bat` in `C:\dev\CitrusPerl\bin` (it might be called `citrusterm32.bat` if you downloaded the 32-bit version), and you get a command prompt with Perl environment ready.
* Then issue the following command:
```
cpan JSON App::cpanminus
```

You will need to open the `citrusterm` prompt every time you want to launch Slic3r, or run Perl for that matters.
Now continue with the installing dependencies section.

# Installing the dependencies
## Installing the Boost libraries
# Slic3r is known to work with [Boost 1.59.0](https://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.7z/download). 1.61.0 changed things and thus the build instructions do not work for it. 
Download them from the Boost website. The official binaries won't work since they're compiled for MSVC. Extract the sources to C:\dev\boost_1_59_0. Run the following instructions from the Perl command prompt 
````
cd C:\dev\boost_1_59_0
bootstrap.bat mingw
b2 toolset=gcc link=static runtime-link=static variant=release
````

## Getting the Perl module dependencies
For Strawberry Perl 5.24.0 (32bit) and 5.18.3 (64bit), there is an archive of the local-lib directory, which speeds things up markedly and avoids some common issues with building dependencies: https://bintray.com/lordofhyphens/Slic3r/Slic3r_Dependencies/Dependencies-1.3.0-dev

# Getting the Slic3r source
The best way for getting the source is to install git so that you can stay up-to-date easily.

## Installing Git for Windows
You can install Git by downloading this package:
 * [Git for Windows](https://git-scm.com/download/win)

If asked, choose to run git from Windows prompt (_adjust path environment_) instead of git Bash. Line ending conversions don't matter, choose the default.

There are also several alternatives:
 * [GitHub for Windows](http://windows.github.com/) Simplified and GUI tools developed by GitHub team.
 * [TortoiseGit](https://code.google.com/p/tortoisegit/) GUI with shell integration. UI inspired by TortoiseSvn.
 * [Msysgit](http://code.google.com/p/msysgit/downloads/list?can=3&q=official+Git). The port of the original Git library, provides command prompt and API. The GUI ports listed above actually depends and includes a copy of msysgit.

## Cloning the source
Open a command prompt and move to the directory where you want to create a Slic3r working copy.
Then issue this command: `git clone git://github.com/alexrj/Slic3r.git` or `git clone http://github.com/alexrj/Slic3r.git`
It will create a `Slic3r` directory in the current position. Issue `git checkout stable` to switch to the stable branch (fewer changes).


# Building Slic3r
* First, verify your Perl command environment is working.  Start the prompt as stated above, then type `perl -v`.  You should get some meaningful message.  Check your perl installation if not.
* Now cd to the folder where Slic3r source code is cloned, and proceed with the build process to verify the dependence installed:
```
cd Slic3r
perl Build.PL
perl Build.PL --gui
```

# Starting Slic3r
If you got the dependencies installed, now you could fire up the Slic3r with still in the command prompt by:
```
perl slic3r.pl
```

To start slic3r with a single click You should create a shortcut with a target that shows to the full path of the "wperl.exe" file and then the full path to Your "slicer.pl" file. For example, `C:\dev\CitrusPerl\bin\wperl.exe C:\Users\YourUsername\Documents\GitHub\Slic3r\slic3r.pl`

Happy Slicing!

# Staying up-to-date

You just need a couple commands to keep your Slic3r copy up-to-date:

```
git pull
perl Build.PL
```

# FAQ

* Got "Can't write to cpanm home '/.cpanm' You should fix it with chown/chmod first." while issuing `cpanm` commands.

  You have to Shift-Right-click on the C: drive and click "Open Command Window Here" from the drop down list. Then in the command window type "mkdir .cpanm". You can close the command window and continue the install.

