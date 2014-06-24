# Step 1: Installing CADET

## Summary
In this tutorial we will download a CADET package suitable for the computer's architecture and install it.

## Step by step

### Determine the architecture of the machine

For the provided CADET binaries it is important to know the bitness of your operating system and MATLAB installation.
We can determine the bitness of the operating system by running the following command in MATLAB:
```matlab
computer
```
The output tells us both the bitness of the operating system and the operating system itself (to some extent).
Let's decode the output using the following table:

| Output  | Operating System | OS Bitness |
|---------|------------------|------------|
| PCWIN   | MS Windows       | 32         |
| PCWIN64 | MS Windows       | 64         |
| GLNXA64 | Linux            | 64         |
| MACI64  | Apple Mac OS X   | 64         |

At the moment, if your operating system is *not Windows* you need to build CADET yourself.
This is explained in the "[[How to build CADET|How to build CADET]]" guide.

In order to choose the correct package to download, we need to determine the bitness of the MATLAB installation:
```matlab
mexext
```
Again, the output is decoded with the following table:

| Output    | Bitness |
|-----------|---------|
| mexa64    | 64      |
| mexmaci64 | 64      |
| mexw32    | 32      |
| mexw64    | 64      |

Now we can choose the correct package to download:

| Operating System                   | OS Bitness | MATLAB Bitness | Package                          |
|------------------------------------|------------|----------------|----------------------------------|
| MS Windows XP, Windows Server 2003 | 32         | 32             | cadet-xp-x86                     |
| MS Windows 7, Windows 8            | 32         | 32             | cadet-win7-x86                   |
| MS Windows 7, Windows 8            | 64         | 64             | cadet-win7-x64                   |
| Linux                              | 64         | 64             | Not available, [[build yourself|How to build CADET]]. |
| Mac OS X                           | 64         | 64             | Not available, [[build yourself|How to build CADET]]. |
| MS Windows                         | 64         | 32             | Not available, use 64 bit MATLAB |

Note that the bitness of MATLAB has to match the bitness of the operating system.
Unfortunately, packages are not provided for Linux and Mac OS X.

Finally, download the package determined from the previous table from the [release page](https://github.com/modsim/cadet/releases).
The packages provided on that page correspond to the different versions released and provide the most stable and tested code.
If you (too) like to live dangerously, you can download one of the nightly builds at [cadet-web.de](http://www.cadet-web.de/downloads/nightly).
Nightly builds are packaged every night and, hence, contain the most recent code and features.
However, they are usually not tested very well and may be unstable or buggy.

### Install CADET

Once we have downloaded a package matching our machine, we can go on and install it.
Extract the archive to your desired installation directory.
Fire up MATLAB and change to the extracted `cadet` directory inside your installation directory.
Run the `installCADET.m` script in the directory.
In the command window, you should see an output similar to this one:
```matlab
>> installCADET
Adding C:\Users\JohnDoe\Documents\cadet to MATLAB PATH
Adding C:\Users\JohnDoe\Documents\cadet\bindings to MATLAB PATH
Adding C:\Users\JohnDoe\Documents\cadet\bin to MATLAB PATH

CADET version 2.2.0 is now installed. Try an example to test the installation.
To avoid calling this script on every startup of MATLAB, save the current path.

ans =

     1
```

If you do not get a similar output, please check the [[troubleshooting page|Troubleshooting]].
Note that the paths posted above will most certainly not meet yours.

The CADET package is now installed and ready to be used.
However, as the message says, you need to run the `installCADET.m` script every time you start MATLAB.
Since this is inconvenient, we can save the current MATLAB path freeing us from having to run the install script on each start.

## What's next?

In [[Step 2|Tutorial.Step 2]] we will build our first simple forward simulation.
