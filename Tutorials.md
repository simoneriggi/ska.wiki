# Using CAESAR

I managed to build the project with success and now what should I do?   
Here you find some examples. 

## **1. Configuration**
CAESAR uses the ROOT framework and generates dictionaries for all relevant classes, including the `Img` class. This enables to use the CAESAR classes in the ROOT CLI. To do that you should put these lines in your `.rootlogon.C` file.   

    gSystem->Load("[path to CAESAR libImg.so]");  
    gROOT->ProcessLine(".include [path to CAESAR include dir]");    
    gInterpreter->AddIncludePath("[path to CAESAR include dir]");	 

The `.rootlogon.C` is loaded every time the ROOT console is started. At this point you can use CAESAR inside ROOT. For example:

   //Open the ROOT console from Linux prompt
   $ root  

   // Inside the ROOT console
   Img* img= new Img("myimage","myimage",100,0,100,100,0,100);//create a new image    
   img->FillPixel(1,1,10);//fill pixel   
   // etc etc...   

This is good for simple tasks or for drawing stuff. For more complex tasks, you should actually write macros or higher level classes using CAESAR API, like it is currently done in the provided examples described in the following sections.   

## **2. Computing the background and noise maps**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.**   
You can use the executable _FindBackground_ built in the main CAESAR directory:    

    $ ./FindBackground --config=[config file]
    
As you can imagine, the `FindBackground` simply uses the CAESAR `Img` and `BkgFinder` class methods.  
A sample configuration file (_config_findBackground.cfg_) is provided in the `config` directory:   

    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile   data/ScorpioFaintSNRField.fits     | Input image filename (ROOT or FITS)     
    outputFile  BkgOutput.root                     | Output filename for storing source finding info (ROOT format)    
    #    
    #======================    
    #==   BKG SETTINGS   ==    
    #======================    
    useLocalBkg  T                | Use local background calculation instead of global bkg (T/F)     
    localBkgMethod  1             | Local background method (1=Grid, 2=Superpixel)    
    bkgEstimator  2               | Background estimator (1=Mean,2=Median,3=Robust,4=RobustSimple,5=naive,6=BiWeight,7=ClippedMedian)    
    localBkgBoxSize  90  90       | Size of local background box in pixels    
    localBkgGridSize  18  18      | Size of local background grid in pixels used for bkg interpolation     
    

The meaning of each parameter is reported in the configuration file. More details are available in the CAESAR reference paper (Section 3.1).   
The application produces a ROOT file (with name specified in the `outputFile` config option) with three CAESAR image object stored:    

- `BkgMap`: the background map
- `NoiseMap`: the noise map
- `SignificanceMap`: the significance map computed as (img-bkg)/noise   

You can access (read, plot, manipulate) these maps using ROOT CLI or macros. if you are not familiar with ROOT here's a macro example (say it is called macro.C).

    //Open file (you can see file content in ROOT CLI by typing '.ls' at the root prompt)
    TFile* inputFile= new TFile("BkgOutput.root","READ");

    //Get access to significance map   
    Img* zmap= (Img*)inputFile->Get("SignificanceMap");

    //Draw the map with COLZ option
    zmap->SetStats(0);//disable drawing of stats box in canvas   
    zmap->Draw("COLZ");   

    //Do whatever you want with Img API, e.g. compute & print stats    
    zmap->ComputeStats(true,false,true);   
    zmap->DumpStats();   
    


