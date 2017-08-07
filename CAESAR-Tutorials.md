# **CAESAR Examples**

In this wiki section you find some guidance on how to run the examples provided with CAESAR:

[1. Estimating the background and noise map from an input image](#1-estimating-the-background-and-noise-maps)    
[2. Extracting compact sources present in an input image](#2-extracting-compact-sources)  
[3. Producing a residual image from an input image with bright point-like sources filtered](#3-estimate-a-residual-image-with-bright-sources-filtered)   
[4. Estimating a saliency map from an input image](#4-estimating-the-saliency-map)    
[5. Extracting extended sources present in an input image](#5-extracting-extended-and-diffuse-sources)   

## **1. Estimating the background and noise maps**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.** It is also possible to use input images stored as CAESAR Img object in a ROOT file.  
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
   
The images below show the results of the background finder run on a sample image provided in this repository (`data/ScorpioSNRField.fits`). 

Input image (units: mJy/beam) |  Bkg map (units: mJy/beam)  
:-------------------------:|:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField.jpg' width="300" height="268">   |  <img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_BkgMap.jpg' width="300" height="268"> 

Noise map (units: mJy/beam) |  Significance Map (units: nsigmas)
:-------------------------:|:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_NoiseMap.jpg' width="300" height="268">   |  <img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_SignificanceMap.jpg' width="300" height="268">

## **2. Extracting compact sources**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.** It is also possible to use input images stored as CAESAR Img object in a ROOT file.    
You can use the executable _FindSource_ built in the main CAESAR directory:    

    $ ./FindSource --config=[config file]
    
A sample (minimum) configuration file (_config_findCompactSources.cfg_) is provided in the `config` directory: 

    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile   input.fits                    | Input image filename (ROOT or FITS)     
    outputFile  output.root                   | Output filename for storing sources (ROOT format)    
    DS9CatalogFile  regions.reg  1            | DS9 region file (.reg) where to store source catalog and region format (1=contour,2=ellipse)
    saveToFile  T                             | Save results to output file (T/F)
    saveImageToFile  F  2                     | Save image to output file: 1=input-image,2=source-residual-image,3=segmented-image (T/F,value)
    isInteractive  F                          | Is interactive run (graphics enabled) (T/F)    
    ##      
    #======================    
    #==   BKG SETTINGS   ==    
    #======================    
    useLocalBkg  T                | Use local background calculation instead of global bkg (T/F)     
    localBkgMethod  1             | Local background method (1=Grid, 2=Superpixel)    
    bkgEstimator  2               | Background estimator (1=Mean,2=Median,3=Robust,4=RobustSimple,5=naive,6=BiWeight,7=ClippedMedian)    
    localBkgBoxSize  90  90       | Size of local background box in pixels    
    localBkgGridSize  18  18      | Size of local background grid in pixels used for bkg interpolation    
    ##
    #=======================      
    #==   SOURCE FINDING  ==   
    #=======================    
    searchBrightSources  T         | Search bright sources (T/F)
    searchFaintSources  F          | Search faint sources after bright source search (T/F)        
    searchNestedSources  F         | Search for nested sources inside candidates tagged as extended (T/F)     
    searchExtendedSources  F       | Search extended sources after bright source removal (T/F)     
    ###
    ### COMPACT SOURCE SEARCH ####     
    minNPix  5                     | Minimum number of pixel to consider a source (value)   
    seedBrightThr  5               | Seed threshold (in nsigmas) in flood-filling algo for bright source extraction (value)    
    mergeThr  2.6                  | Merge threshold (in nsigmas) in flood filling algo for bright/faint source extraction (value)
    searchNegativeExcess  F        | Search compact source with negative excess (holes) (T/F)
    ##  
    ### SOURCE DEBLENDING ####    
    deblendSources  F  0  6                     | Perform source deblending (T/F,curv thr, min npix)    
    ## 
    
We have used here the same background settings used in the previous example. With the above configuration, after computing the significance map, the image is scanned for compact sources with a flood-fill algorithm, assuming a seed significance threshold of 5 sigmas and an aggregation threshold of 2.6 sigmas. A minimum number of pixels equal to 5 is considered in blob finding. No negative excess wrt background are searched. No nested sources are searched. No deblending step is performed over the detected sources.   
A region file is created with the detected source as well as a ROOT file with full source information stored in the `SourceInfo` ROOT TTree. Each source in the tree is a `Source` object. You can view the original image with detected sources in DS9 as:

    $ ds9 input.fits -regions regions.reg
 
The image below shows the compact sources detected in the sample field 

Input image + Compact sources  
:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_CompactSources.jpg' width="500" height="575">   

You can also get full access to detailed source info (parameters, contours, etc) from the ROOT output file using macros, CLI, etc. Source info is stored in the `SourceInfo` ROOT tree. For example, the following code gets access to all detected sources and dumps some basic source parameters:    
    
    {     
      //Open output file with source finding results    
      TFile* f= new TFile("output.root","READ");

      //Get access to source data tree    
      TTree* data= (TTree*)f->Get("SourceInfo");     

      Source* source= 0;    
      data->SetBranchAddress("Source",&source);    
      
      //Loop over all detected sources    
      for(int i=0;i<data->GetEntries();i++)
      {
         //Get i-th source   
         data->GetEntry(i);    

         //Dump source info    
         source->Dump();      

         //Do other stuff with i-th source object      
         //...     
      }    
    }

## **3. Estimate a residual image with bright sources filtered**
Say you have a FITS image (e.g. _input.fits_) with your radio observations and you want to estimate the background and noise maps. **NB: Only single channel fits image are supported, not cubes.**   
You can use the executable _FindSource_ built in the main CAESAR directory:    

    $ ./FindSource --config=[config file]
    
A sample (minimum) configuration file (_config_findResidualImg.cfg_) is provided in the `config` directory: 


    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile   input.fits                    | Input image filename (ROOT or FITS)     
    outputFile  output.root                   | Output filename for storing sources (ROOT format)    
    DS9CatalogFile  regions.reg  1            | DS9 region file (.reg) where to store source catalog and region format (1=contour,2=ellipse)
    saveToFile  T                             | Save results to output file (T/F)
    saveImageToFile  F  2                     | Save image to output file: 1=input-image,2=source-residual-image,3=segmented-image (T/F,value)
    isInteractive  F                          | Is interactive run (graphics enabled) (T/F)    
    ##      
    #======================    
    #==   BKG SETTINGS   ==    
    #======================    
    useLocalBkg  T                | Use local background calculation instead of global bkg (T/F)     
    localBkgMethod  1             | Local background method (1=Grid, 2=Superpixel)    
    bkgEstimator  2               | Background estimator (1=Mean,2=Median,3=Robust,4=RobustSimple,5=naive,6=BiWeight,7=ClippedMedian)    
    localBkgBoxSize  90  90       | Size of local background box in pixels    
    localBkgGridSize  18  18      | Size of local background grid in pixels used for bkg interpolation    
    ##
    #=======================      
    #==   SOURCE FINDING  ==   
    #=======================    
    searchBrightSources  T         | Search bright sources (T/F)
    searchFaintSources  F          | Search faint sources after bright source search (T/F)        
    searchNestedSources  T         | Search for nested sources inside candidates tagged as extended (T/F)     
    searchExtendedSources  F       | Search extended sources after bright source removal (T/F)     
    ###
    ### COMPACT SOURCE SEARCH ####     
    minNPix  5                     | Minimum number of pixel to consider a source (value)   
    seedBrightThr  10              | Seed threshold (in nsigmas) in flood-filling algo for bright source extraction (value)    
    mergeThr  2.6                  | Merge threshold (in nsigmas) in flood filling algo for bright/faint source extraction (value)
    searchNegativeExcess  F        | Search compact source with negative excess (holes) (T/F)
    peakThreshold  5               | Peak significance threshold for nested source search (value)
    ##  
    ### SOURCE DEBLENDING ####    
    deblendSources  F  0  6        | Perform source deblending (T/F,curv thr, min npix)    
    ##    
    ### SOURCE RESIDUAL MAP ###    
    dilateNestedSources  T         | Dilate sources nested inside bright sources (T/F)    
    dilateKernelSize  21           | Size of kernel (odd) to be used in dilation operation (value)     
    dilatedSourceType  2           | Type of bright sources to be dilated from the input image (-1=ALL,1=COMPACT,2=POINT-LIKE,3=EXTENDED)     
    dilateSourceModel  1           | Dilate source model (1=bkg,2=mean,3=median)     
    dilateRandomize  F  1          | Randomize dilation values (T/F, sigma value)     
    ##   
    ### SOURCE SELECTION ####     
    applySourceSelection  T                     | Apply selection cuts to sources (T/F)     
    tagPointSources  T                          | Tag sources as point-like if they pass some morphology cuts (T/F)     
    sourceMinBoundingBox  2                     | Minimum bounding box cut (source tagged as bad if below this threshold) (value)    
    pointSourceCircRatioThr  0.4                | Circular ratio threshold (source passes point-like cut if above this threshold) (value)     
    pointSourceElongThr  0.7                    | Elongation threshold (source passes point-like cut if below this threshold (value)     
    pointSourceEllipseAreaRatioThr  0.6  1.4    | Ellipse area ratio range (source passes point-like cut if within this range (value,value)    
    pointSourceMaxNPix  300                     | Max number of pixels for point-like sources (source passes point-like cut if below this threshold) (value)     
    ##    

As can be seen from the configuration file, we selected in this case to search for bright sources above 10 sigmas wrt the estimated background (same settings as before) and for sources nested inside each detected source. A series of simple selection cuts are applied to each detected source to tag them as point-like. Sources tagged as point-like are dilated from the image according to the filter options specified in the config file. In this case we assumed a dilation kernel of size 21 pixels with each dilated pixel replaced by the estimated background (not randomized) corresponding to that pixel position.    
The input image with the detected sources (point-like shown in red, compact non point-like shown in black) is shown below (left panel). Point-like sources in red are dilated from the image. The corresponding residual image is shown below in the right panel.


Input map with filtered sources |  Residual Map (units: mJy/beam)
:-------------------------:|:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_TaggedPointSources.jpg' width="300" height="268">   |  <img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_ResidualImg.jpg' width="300" height="268">

## **4. Estimating the saliency map**
The saliency filter is a key ingredient in extended source extraction with the hierarchical clustering algorithm provided in CAESAR. A properly tuned saliency map can provide a first-order image segmentation when thresholded.      
To estimate the saliency map from an input image you can use the executable _FindSaliencyMap_ built in the main CAESAR directory:    

    $ ./FindSaliencyMap --config=[config file]
    
A sample (minimum) configuration file (_config_findSaliencyMap.cfg_) is provided in the `config` directory: 

    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile ResidualImgOutput.root          | Input image filename (ROOT or FITS)    
    inputImgName  img_SourceResidual          | Input image name as stored in the ROOT file (only for ROOT file input)    
    outputFile  SaliencyMapOutput.root        | Output filename for storing source finding info (ROOT format)    
    saveToFile  T                             | Save results to output file (T/F)       
    ##    
    #====================    
    #==   SMOOTHING    ==    
    #====================    
    usePreSmoothing  T             | Use a pre-smoothing stage to filter input image (T/F)
    smoothingFilter  2             | Smoothing filter (1=gaus,2=guided) (value)     
    guidedFilterPars  12  0.04     | Guided filter pars (radius,eps) (value,value)    
    ##         
    #==================================      
    #==   SP SEGMENTATION OPTIONS    ==    
    #==================================    
    ## SP Generation options     
    spInitPars  20  1  10                 | Initial SuperPixel partition pars: SIZE, REGULARIZ, MINAREA (value,value,value)     
    useLogContrastInSPGeneration  F       | Use logarithmic contrast to generate initial partition (T/F)    
    ##    
    ### SALIENCY ####     
    # SINGLE RESO PARS    
    saliencyUseRobustPars  F                    | Use robust pars in saliency map computation (T/F)     
    saliencyDissExpFalloffPar  100              | Dissimilarity exponential cutoff parameters (value)    
    saliencySpatialDistRegPar  1                | Spatial-color distance regularization par (value)    
    saliencyNNFactor  1                         | Fraction of most similar neighbors used in saliency map computation (1=all regions) (value)    
    # MULTI RESO PARS
    saliencyResoPars  20  60  10                | Saliency reso pars min/max/step (value,value,value)    
    saliencyFilterThresholdFactor  0.7          | Saliency filter threshold in multi-reso combination (value)    
    saliencyNormalizationMode  2                | Saliency normalization (across scales) mode (1=fixThr,2=adaptThr,3=max,4=mean) (value)       
    saliencyThrRatio  2.8  1.                    | Saliency threshold ratio thr=<saliency>*ratio (value)    
    saliencyImgThrRatio  1.                     | Saliency threshold ratio thr=<img>*ratio to consider salient region as significant (excess) (value)      
    # ADDITIONAL PARS
    saliencyUseBkgMap  T                        | Use bkg map in saliency map computation (T/F)    
    saliencyUseNoiseMap  T                      | Use noise map in saliency map computation (T/F)    
    saliencyUseCurvatureMap  F                  | Use curvture map in saliency map computation (T/F)    
    ##################      
    
We have used the residual image computed in the previous example as input. The input image is first smoothed with a guided filter and then over-segmented in superpixels or regions. A superpixel size of 20 pixels is adopted, with a minimum number of pixels equal to 10. The superpixel regularization parameter, ruling the intensity vs spatial clustering, is set to 1 (equal weights).  
For each region _i_ the saliency _Si_  is computed according to the following formula:    
    
    
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SaliencyMathFormula.jpg' width="450" height="245">     
    
    
The _saliencyDissExpFalloffPar_ rules how the regions similarities are weighted in the saliency estimation. It is one of the most sensitive parameters to be tuned.  
The _saliencySpatialDistRegPar_ balances the spatial and color dissimilarity measures in the total dissimilarity between two regions. The spatial dissimilarity was found of almost negligible impact.  
The _saliencyUseRobustPars_ allows to use the median in place of the mean region intensity in the color dissimilarity term.   
The _saliencyNNFactor_ allows to use all (if equal to 1) or only a fraction of the most similar regions (neighbors) in the saliency estimation of each region.
These are basically the parameters to be used to derive the single resolution saliency map, with resolution given by the superpixel area parameter (20 pixels in this case).   

It is possible to compute a multi-resolution saliency map that combines saliency maps at different scales. You can customize the desired scales with the _saliencyResoPars_ parameter and configure how the scales are combined with the _saliencyFilterThresholdFactor_, _saliencyNormalizationMode_, _saliencyThrRatio_ and _saliencyImgThrRatio_ parameters. 

It is also possible to combine to the multiresolution map additional maps like the noise, background and curvature maps, which also show a sensitivity on diffuse emission.

The single-reso saliency map is shown below on the left panel. The right panel shows a multi-resolution saliency map with background and noise maps combined.

Single-reso saliency |  Multi-reso saliency + bkg + noise
:-------------------------:|:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_SingleResoSaliencyMap.jpg' width="300" height="268">   |  <img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_MultiResoSaliencyMap.jpg' width="300" height="268">
 


## **5. Extracting extended and diffuse sources**
To detect the extended and diffuse sources present in the input image used as example in the previous examples we consider the residual image with compact bright sources subtracted as the input image. 
You can use the executable _FindSource_ built in the main CAESAR directory:    

    $ ./FindSource --config=[config file]
    
A sample (minimum) configuration file (_config_findExtendedSources.cfg_) is provided in the `config` directory: 



    #===================    
    #==    MAIN       ==     
    #===================    
    inputFile   input.fits                    | Input image filename (ROOT or FITS)     
    outputFile  output.root                   | Output filename for storing sources (ROOT format)    
    DS9CatalogFile  regions.reg  1            | DS9 region file (.reg) where to store source catalog and region format (1=contour,2=ellipse)
    saveToFile  T                             | Save results to output file (T/F)
    saveImageToFile  F  2                     | Save image to output file: 1=input-image,2=source-residual-image,3=segmented-image (T/F,value)
    isInteractive  F                          | Is interactive run (graphics enabled) (T/F)    
    ##   
    #=======================        
    #==   SOURCE FINDING  ==     
    #=======================    
    searchBrightSources  F                      | Search bright sources (T/F)    
    searchFaintSources  F                       | Search faint sources after bright source search (T/F)     
    searchExtendedSources  T                    | Search extended sources after bright source removal (T/F)    
    searchNestedSources  F                      | Search for nested sources inside candidates tagged as extended at first round (T/F)    
    ##    
    ### EXTENDED SOURCE SEARCH    
    extendedSearchMethod  2                     | Extended source search method (1=WaveletThresholding,2=SPSegmentation,3=ChanVese)    
    useResidualImageInExtendedSearch  F         | Use residual image (with selected sources dilated) as input for extended source search (T/F)     
    usePreSmoothing  T                          | Use a pre-smoothing stage to filter input image for extended source search (T/F)    
    ##   
    ### SOURCE DEBLENDING   
    deblendSources  F  0  6                     | Perform source deblending (T/F,curv thr, min npix)    
    ##    
    #==================================    
    #==    SP SEGMENTATION OPTIONS   ==    
    #==================================
    ### SUPERPIXEL GENERATION 
    spInitPars  20  1  10            | Initial SuperPixel partition pars: SIZE, REGULARIZ, MINAREA (value,value,value)   
    useCurvatureInSPMerging  T       | Use curvature in superpixel distance calculation (T/F)
    ##    
    ### SUPERPIXEL MERGING
    spHierMergingPars  1  0.3  0.5  3           | Hierarch algo pars: MIN_SEGMENTS, MERGING_RATIO, DIST_REGULARIZATION, DIST_THRESHOLD (value,value,value,value)   
    spHierMergingMaxDissRatio  1000  1.05       | Maximum mutual dissimilarity among regions for merging 1st and 2nd neighbors es. 1.15 (value)    
    spMergingEdgeModel  2                       | Edge model (1=Kirsch,2=Chan-Vese) (value)    
    use2ndNeighborsInSPMerging  T               | Use 2nd-order neighbors in superpixel merging (T/F)    
    usePixelRatioCut  T  0.4                    | Use pixel ratio to tag background regions (if npix/npixtot>cut)  (T/F,value)    
    tagSignificantSP  T  1  0.5                 | Tag significant superpixels if fraction of significant subregions is above cut (1=saliency,2=Mahalanobis) (T/F,method,cut)    
    ##
    ### SALIENCY ####     
    # SINGLE RESO PARS    
    saliencyUseRobustPars  F                    | Use robust pars in saliency map computation (T/F)     
    saliencyDissExpFalloffPar  100              | Dissimilarity exponential cutoff parameters (value)    
    saliencySpatialDistRegPar  1                | Spatial-color distance regularization par (value)    
    saliencyNNFactor  1                         | Fraction of most similar neighbors used in saliency map computation (1=all regions) (value)    
    # MULTI RESO PARS
    saliencyResoPars  20  60  10                | Saliency reso pars min/max/step (value,value,value)    
    saliencyFilterThresholdFactor  0.7          | Saliency filter threshold in multi-reso combination (value)    
    saliencyNormalizationMode  2                | Saliency normalization (across scales) mode (1=fixThr,2=adaptThr,3=max,4=mean) (value)       
    saliencyThrRatio  2.8  1.                    | Saliency threshold ratio thr=<saliency>*ratio (value)    
    saliencyImgThrRatio  1.                     | Saliency threshold ratio thr=<img>*ratio to consider salient region as significant (excess) (value)      
    # ADDITIONAL PARS
    saliencyUseBkgMap  T                        | Use bkg map in saliency map computation (T/F)    
    saliencyUseNoiseMap  T                      | Use noise map in saliency map computation (T/F)    
    saliencyUseCurvatureMap  F                  | Use curvature map in saliency map computation (T/F)    
    ##################    
    #=========================================    
    #==    CHAN-VESE SEGMENTATION OPTIONS   ==    
    #=========================================    
    cvTimeStepPar  0.007      | Chan-Vese time step par, i.e. 0.1 (value)
    cvWindowSizePar  1        | Chan-Vese window size par, i.e. 1 (value)     
    cvLambdaPar  1  2         | Chan-Vese lambda pars, i.e. 1-2 (value,value)    
    cvMuPar  0.5              | Chan-Vese mu par, i.e 0.5 (value)    
    cvNuPar  0                | Chan-Vese nu par, i.e. 0 (value)    
    cvPPar  1                 | Chan-Vese p par, i.e. 1 (value)     
    ###   
    
    
As can be seen from the config file we considered the residual image as input. As in the previous example we smoothed the input map with a guided filter and used the same options for superpixel segmentation and saliency map estimation. The main parameters ruling the hierarchical merging of superpixels are the _spHierMergingPars_ and _spHierMergingMaxDissRatio_. The first option _spHierMergingPars_ includes this set of parameters: 

- the minimum number of regions to be reached to stop the hierarchical merging (in this case set to 1). Region merging is also stopped if no more regions can be merged according to the merging criteria specified in the configuration    
- the maximum fraction of region that can be merged at each hierarchical level (in this case a 30%)    
- a regularization parameter balancing similarity and edgeness terms in region dissimilarity measure (in this case 0.5)    
- the absolute dissimilarity threshold used to allow/prevent merging at each iteration    

The second option _spHierMergingMaxDissRatio_ includes the relative dissimilarity thresholds to allow/prevent merging of 1st- and 2nd-order neighbor regions. In this case we set a high threshold for the first parameter to allow 1st-level neighbors to be always merged.   
   
The image below (left panel) shows the resulting image segmentation obtained after running the algorithm with the above configuration. The detected extended sources are superimposed to the original radio image (not the residual one) in the right panel. Extended sources are shown with green contours while the compact sources found in a previous example (see above) are represented with red contours.

Segmented image |  Input map + compact + extended sources
:-------------------------:|:-------------------------:
<img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_CompactAndExtendedSources.jpg' width="300" height="268">   |  <img src='https://github.com/simoneriggi/ska/blob/master/caesar_old/share/SCORPIO_SNRField_SegmentedMap.jpg' width="300" height="268">
 

