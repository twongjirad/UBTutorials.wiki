Here we describe how to do two tasks:

    1. Run MC events through a network in order to extract softmax scores and make a plot
    2. Train a network on some MicroBooNE MC data

All are done on Nudot.


## Setup Code

We will use Caffe and LArCV.  I will assume that you have LArCV installed.  We'll setup the environment to use an installation of caffe already on the computer.

Begin by getting the tutorial code:

     git clone https://github.com/LArbys/UBImageNetTune.git
     cd UBImageNetTune

We now assume we'll be in the UBImageNetTune directory.

First, setup ROOT (we use a copy on the computer). This should be setup by default. Try 'root -b'.  If not, run
  
     source setup_root.sh

Next, setup Caffe

     source setup_caffe_env.sh

Next, we need to have LArCV. If you've installed it already, go to your LArCV folder and set it up.  

     cd [your LArCV folder]
     source configure.sh

Otherwise, build it (ROOT and caffe must be setup)

     git clone https://github.com/LArbys/LArCV.git
     cd LArCV
     source configure.sh
     cd ../

OK. If everything worked the following should work after typing in the commands

     caffe

You'll see:

     caffe: command line brew
     usage: caffe <command> <args>
     
     commands:
       train           train or finetune a model
       test            score a model
       device_query    show GPU diagnostic information
       time            benchmark model execution time

      Flags from tools/caffe.cpp:
        -gpu (Optional; run in GPU mode on given device IDs separated by ','.Use
          '-gpu all' to run on all available GPUs. The effective training batch
           size is multiplied by the number of devices.) type: string default: ""
        -iterations (The number of iterations to run.) type: int32 default: 50
        -model (The model definition protocol buffer text file.) type: string
           default: ""
        -sighup_effect (Optional; action to take when a SIGHUP signal is received:
           snapshot, stop or none.) type: string default: "snapshot"
        -sigint_effect (Optional; action to take when a SIGINT signal is received:
           snapshot, stop or none.) type: string default: "stop"
        -snapshot (Optional; the snapshot solver state to resume training.)
           type: string default: ""
        -solver (The solver definition protocol buffer text file.) type: string
          default: ""
        -weights (Optional; the pretrained weights to initialize finetuning,
          separated by ','. Cannot be set simultaneously with snapshot.)
          type: string default: ""

These are the commands to the caffe executable. To remind yourself of them in the future, just type 'caffe' again.


