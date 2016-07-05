### the answer

We'll try to maintain uboonecode git repo. branches that are ready for file generation. Here are the specific instructions. In the places you see 'myubcode', feel free to replace with a more sensible name.

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    ups list -aK+ uboonecode
    setup uboonecode v05_08_00_02 -q e9:prof
    cd /uboone/app/users/[fnal username]
    mkdir myubcode
    cd myubcode
    mrb newDev
    source localProducts_larsoft_v05_08_00_e9_prof/setup
    cd srcs
    mrb g uboonecode
    cd uboonecode
    git checkout -b feature/[your username]_v05_08_00_01_dl_v00 origin/v05_08_00_01_dl_v00
    mrbsetenv
    cd .. (or from anywhere)
    mrb i


### annotated

setup the UPS system

    source /grid/fermiapp/products/uboone/setup_uboone.sh

print out a list of uboonecode versions

    ups list -aK+ uboonecode

setup the version you desire.  for this example using "v05_08_00_02" with qualifier "e9:prof". The version updates a lot.

    setup uboonecode v05_08_00_02 -q e9:prof

make a new directory for your copy of uboonecode

    mkdir myubcode
    cd myubcode

make a new mrb environment

    mrb newDev

setup the environment for the code. note that the * is not part of the command.

    source localProducts[...]/setup

checkout some code.  (Note that if you are only running programs and note developing) you can skip this and the next step.)

    cd srcs
    mrb g uboonecode (and/or larcore, lardata, larsim, etc.)

we are checking out a specific version. by default, mrb leaves you at the head of the repository. checkout the specific branch (actually make your own branch version that tracks the specific branch via)

    git checkout -b feature/[username]_v05_08_00_01_dl_v00 origin/v05_08_00_01_dl_v00

setup the environment

    mrbsetenv

build (and install) the checkout code (or the code you've modified)

    mrb i

Get coffee.

Next time to reload this environment

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    cd myubcode
    source localProducts*/setup
    mrbsetenv


Note, that by default, when you check out a new copy of uboonecode (the 'mrb g' command above), you are placed on the develop branch.   If you want to checkout a specific tagged version of uboonecode, then checkout this [page](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Checkout-a-specific-Tag-of-UBooNE-Code).

### Some potential problems:

Put any bugs you find here:


    