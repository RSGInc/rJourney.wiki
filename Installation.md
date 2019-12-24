rJourney is a compiled Delphi (Pascal) program that runs on Windows 64-bit architecture. It requires the following environment setup to properly run:
  - A [pre-compiled executible](https://github.com/RSGInc/rJourney/blob/master/rJourney_1_4.exe) of rJourney
  - An installation of the [HDF5-1.8.19](https://www.hdfgroup.org/2017/06/release-hdf5-1-8-19-newsletter-155) library. (Be sure the DLL is available on your system path: e.g. `path=C:\Program Files\HDF_Group\HDF5\1.8.19\bin\;%PATH%`)
  - Enough memory and disc space to run the model

Memory and disk space requirements depend on the size of the input data. The FHWA configuration requires at least 10GB of free disc space and 4GB of memory to run.

### Install and run the FHWA example
  - Download a [zipped version of the repository](https://github.com/RSGInc/rJourney/archive/master.zip)
  - Download the [large inputs file](https://github.com/RSGInc/rJourney_resources/raw/master/inputs.zip)
  - Download and install [hdf5-1.8.19-Std-win10_64-vs2015.zip](https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8/hdf5-1.8.19/bin/windows/hdf5-1.8.19-Std-win10_64-vs2015.zip)
  - Optional: Download the [text versions](https://github.com/RSGInc/rJourney_resources/raw/master/text_inputs.zip) of the input matrices (default is OMX)
  - Optional: Download the [500-zone sample household file](https://github.com/RSGInc/rJourney_resources/blob/master/azure_inputs/us_synpop_hh3_500_zone_sample.dat) for faster runtime
  - Unzip the inputs into the project folder, and create a new empty directory named 'outputs'
  - Open Command Prompt in the project folder
  - run `rJourney_1_4.exe .\rJourney_example_config.txt`


### Optional: Build rJourney from source
  - Install the [Free Pascal Compiler](https://sourceforge.net/projects/lazarus/files/Lazarus%20Windows%2064%20bits/Lazarus%202.0.4/)
    - Make sure to use the 64-bit version since the 32-bit version won't work
  - Compile rJourney:
    - Open Command Prompt in the project folder
    - run `fpc -Mdelphi -Ci -CR -Sh rJourney_1_4.pas`