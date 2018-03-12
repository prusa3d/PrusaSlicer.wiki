&nbsp;

### Note: This wiki page is out of date. Please have a look at the [new how-to](https://github.com/prusa3d/Slic3r/blob/master/doc/How%20to%20build%20-%20Windows.md) that is now part of the source tree in the `doc` subdirectory.

&nbsp;

---

Following pieces are required to compile the Slic3r Prusa Edition from sources:
* git for pulling the sources from the repository (https://git-scm.com/download/win)
* Perl distribution (http://strawberryperl.com/ or compiled from sources https://www.perl.org/, or our binary distribution)
* boost library http://www.boost.org/
* Intel Thread Building Blocks https://www.threadingbuildingblocks.org/
* A working C++ compiler (minGW bundled with Strawberry Perl or Visual Studio Community 2013)

The Slic3r Prusa Edition is configured to link boost and Intel Thread Building blocks statically on Windows by default as this produces a more compact code and the static linking makes the binary distribution easier.

The recommended way to compile Slic3r Prusa Edition on MS Windows is to use the Visual Studio Community 2013 free compiler and debugger suite together with our pre-compiled Perl distribution, pre-compiled Intel Thread Building Blocks and the stock pre-compiled boost library. 

One can also compile Slic3r PE with the Strawberry Perl distribution and its bundled MinGW compiler suite, but the latest Strawberry Perl 64bit distributions have a flawed C++ exception handling [alexrj#3561](https://github.com/alexrj/Slic3r/issues/3561), and Slic3r runs around 10% percent faster when compiled with Visual Studio anyway. Also the Visual Studio has a superb debugger, which will be important for those willing to join the development.

We don't recommend Citrus Perl as it is not maintained since April 2013.

# Compile using a free Visual Studio Community 2013

One may compile the Perl interpreter and all the dependencies using the free [Visual Studio Community 2013](https://www.visualstudio.com/vs/older-downloads/), though there are many rough edges and obstacles along the way.

To make your life easier, we have prepared a binary Perl distribution with all the dependent GUI and non-GUI modules pre-compiled. Just unpack one of the wperl zips into c:\
* 32 bit, release mode [wperl32-5.24.0-2017-03-06.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=wperl32-5.24.0-2017-03-06.7z)
* 64 bit, release mode [wperl64-5.24.0-2017-03-06.7z](https://dl.bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/wperl64-5.24.0-2017-03-06.7z)
* 64 bit, release mode [wperl64d-5.24.0-2017-03-06.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=wperl64d-5.24.0-2017-03-06.7z)

You can then start C:\wperlXX\cmdline.lnk to get a Windows command line with a Perl interpreter, CPAN and CPANM preconfigured, and with the wxWidgets installed.

To compile Slic3r, you will have to install [Visual Studio Community 2013](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-community-vs), Intel Thread Building Blocks and boost libraries.

It is recommended to get the pre-compiled boost library. Start the self-extracting archive and let it extract to the default location, which is c:\local
* [boost_1_63_0-msvc-12.0-32.exe](https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-12.0-32.exe/download)
* [boost_1_63_0-msvc-12.0-64.exe](https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-12.0-64.exe/download)

You will also need the pre-compiled Intel Thread Building Blocks. We have prepared a binary distribution pre-compiled for static linking. Get it here [TBB_2017_Update_3_for_CMake.7z](https://bintray.com/bubnikv/wxPerl-for-Slic3r-with-VisualStudio/download_file?file_path=TBB_2017_Update_3_for_CMake.7z) and extract it to c:\local as well.

To compile Slic3r Prusa Edition with all the above mentioned components installed, just open the command line by starting
C:\wperlXX\cmdline.lnk, pull the sources from git, compile and enjoy.

Attention! Please make sure that there is neither another Perl nor a mingw compiler installed in your system path. If you installed a Strawberry Perl installer, than this is certainly your case. In that case you need to open the System settings and remove the Strawberry & mingw paths from the system wide PATH variable, and then restart the command window. You may view the PATH settings by an `echo %PATH%` command.


```
cd c:\local
git clone git://github.com/prusa3d/Slic3r
cd Slic3r
perl Build.PL
perl Build.PL --gui
mkdir build
cd build
cmake .. -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release
nmake
ctest --verbose
cd ..
perl slic3r.pl
```

For parallel compilation, the make replacement [Ninja](https://ninja-build.org/) is recommended.

# Compile using a Strawberry Perl

COMPILATION ON STRAWBERRY PERL IS CURRENTLY NOT TESTED. REPORTS ARE WELCOME.

Strawberry Perl comes with the MinGW packaged in an MSI installer or as rellocatable ZIP archives. The installer touches the environment variables such that it integrates itself into the Windows shell.

At the time of writing we recommend Strawberry Perl 5.18 as it currently avoids a [known bug](https://github.com/alexrj/Slic3r/issues/3561) in Slic3r on 64-bit systems, but the Slic3r Prusa Edition works around the bug, so the latest Strawberry Perl may be used as well.

* Download a copy from http://strawberryperl.com/
* Install it, following the on screen instruction. Basically that means keep clicking Next.
* Now your command prompt is loaded with Perl. You start the command prompt with...
  * In the Start Menu, `All Programs`, then `Accessories`, finally `Command Prompt`
  * Press `Win+R`, type `cmd`, then Enter.
  * For Vista/Windows 7: open the Start menu, type `cmd` in the search box, then Enter.

## Installing the Boost libraries
Download boost sources from http://www.boost.org/. The official binaries won't work since they're compiled for MSVC. Extract the sources to C:\dev\ and run the following instructions from the Perl command prompt 
````
cd C:\dev\boost_XXX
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
Then issue this command: `git clone git://github.com/prusa3d/Slic3r.git` or `git clone http://github.com/prusa3d/Slic3r.git`
It will create a `Slic3r` directory in the current position.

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

To start slic3r with a single click You should create a shortcut with a target that shows to the full path of the "wperl.exe" file and then the full path to Your "slicer.pl" file. For example, `C:\strawberry\bin\wperl.exe C:\Users\YourUsername\Documents\GitHub\Slic3r\slic3r.pl`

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

# Feedback

* 2/2018 - In order to build the C++ library with cmake I had to use the following command line. This woulda ppear to indicate an issue with the cmake scripts. This lead to a successful build using msvc 12.0.
```
cmake .. -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DTBB_LIBRARIES=C:\local\tbb\lib\intel64\vc12\tbb_static.lib -DTBB_LIBRARIES_RELEASE=C:\local\tbb\lib\intel64\vc12\tbb_static.lib -DBoost_LIBRARY_DIRS=C:\local\boost_1_63_0\lib64-msvc-12.0 -DTBB_INCLUDE_DIRS=C:\local\tbb\include
```