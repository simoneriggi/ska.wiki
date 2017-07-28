# CAESAR Examples

In this wiki section you find some guidance on how to run the examples provided with CAESAR:

1. Estimating the background and noise map from an image
2. Extracting compact and extended sources present in an image 

## **1. Computing the background and noise maps**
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
    
## **2. Extracting compact sources**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.**   
You can use the executable _FindSource_ built in the main CAESAR directory:    

    $ ./FindSource --config=[config file]
    
A sample configuration file (_config_findCompactSources.cfg_) is provided in the `config` directory: 

    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile   data/ScorpioFaintSNRField.fits     | Input image filename (ROOT or FITS)     
    outputFile  CompactSourceOutput.root           | Output filename for storing sources (ROOT format)    
    saveToFile  T                                  | Save results to output file (T/F)
    saveImageToFile  F  2                          | Save image to output file: 1=input-image,2=source-residual-image,3=segmented-image (T/F,value)
    # 