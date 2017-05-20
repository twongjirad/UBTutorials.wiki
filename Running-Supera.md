These instructions are used for converting larsoft data into larlite/larcv files.

![Supera](https://github.com/twongjirad/UBTutorials/blob/master/supera.JPG)

# Build the environment

* (Setup a uboonecode evironment)[https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment] for version v06_34_00. 

* Before building the code (`mrb i`) make sure to go into the uboonecode source and check out the `develop_dl` branch.  In `srcs/uboonecode` type `git checkout develop_dl`

* Right now the v06_34_00 version of `OpdetWaveform.h` has a bug.  You need to get the trunk version of this repository.  Go into `srcs` and type `mrb g lardataobj`

* do `mrbsetenv`. Note that if you followed all the instructions for setting up the uboonecode environment, that means you built without any of the changes in steps 2 and 3.  Do `mrb z` to clear the build folder.  Then `mrbsetenv` again.

* now build: `mrb i -j4`

# Running the code

You should be able to go into `srcs/uboonecode/uboone/LArCVImageMaker` and run `test_supera.fcl`.  This will make the following files

* larcv_data_[timestamp].root
* larlite_opdigit_[timestamp].root
* larlite_opreco_[timestamp].root
* larlite_reco2d_[timestamp].root

