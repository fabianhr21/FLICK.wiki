Now, to use the wind-nn on the generated STL you should have downloaded the generator.pt checkpoint and set the correct environment.

In the FLICK pre-processing folder, with the generated STL on FLICK/, run 'python ./STL2GeoTool.py -stl_basename 275-76_Buildings -step_size 512 -stl_dir "../"' to generate the h5 input file for the neural network.

Then run 'mpirun -n 1 python new-inference-script.py -data_sample_basename 275-76_Buildings -input_xdim 512 -input_ydim 512' in wind-nn/ to generate the inference. This will generate an inference field like this:




