These instructions are used for converting larsoft data into larlite/larcv files.

![Supera](https://github.com/twongjirad/UBTutorials/blob/master/supera.JPG)

# Build the environment

* (Setup a uboonecode evironment)[https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment] for version v06_36_00. 

* Before building the code (`mrb i`) make sure to go into the uboonecode source and check out the `develop_dl` branch.  In `srcs/uboonecode` type `git checkout develop_dl`.

* Before proceeding, its a good idea to check that develop_dl hasn't progressed past the uboonecode version you setup.  Go to `srcs/uboonecode/ups/product_deps` and look for the uboonecode version number and qualifier.

      # The version must be of the form vxx_yy_zz (e.g. v01_02_03)
      parent uboonecode v06_36_00
      defaultqual e14

  If neither match, sorry, you have to start from the beginning with the correct version number. Note that once you build and get things setup, you don't have to do this check until you decide to make a new code environment (usually to use the latest version of this branch).

* run `mrbsetenv`

* now build: `mrb i -j4`

# Running the code

You should be able to go into `srcs/uboonecode/uboone/LArCVImageMaker` and run `lar -c test_supera.fcl -s [larsoft file]`.  This will make the following files

* larcv_data_[timestamp].root
* larlite_opdigit_[timestamp].root
* larlite_opreco_[timestamp].root
* larlite_reco2d_[timestamp].root

It's (hopefully) that easy now.

