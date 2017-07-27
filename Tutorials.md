# Using CAESAR

I managed to build the project with success and now what should I do?   
Here you find some examples. 

## **1. Computing the background and noise maps**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.**   
You can use the executable _FindBackground_ built in the main CAESAR directory:    

    `$ ./FindBackground --config=[_config file_]`   
    
   

A sample configuration file (_config_findBackground.cfg_) is provided in the `config` directory:   

 
