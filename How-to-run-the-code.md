# How to run the code

## Git Clone the Code

`git clone https://github.com/fnivek/mobile_robotics_final.git`

## Usage

First go to the correct path in your Matlab.

### Run the Model-to-Scene Experiment

Run the experiment with our example data and default setting by: 

`run('mts',false)`

### Run the Model-to-Model Experiment

Run the experiment with our example data and default setting by:

`run('mtm',false)`

### Run the Frame-to-Frame Experiment

Run the experiment with our example data and default setting by:

`run('ftf',false)`

### Tips

* You need the [Aerospace Toolbox](https://www.mathworks.com/help/aerotbx/) in Matlab to run optimize.m
* If you want to make a video, please set the makeVideo to true.
* If you want to down sample the data, please set the down sample ratio.
* If you want to use your own data, please pass the paths to your data to run.m:

`run(type, makeVideo, path_to_model, path_to_scene, ds_ratio_source, ds_ratio_target)`