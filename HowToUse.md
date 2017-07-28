# How to use CAESAR?

I managed to build the project with success and now what should I do?   
CAESAR library is built upon the ROOT framework and can be used in Linux OS (in principle usable also in MacOS but not tested) in different ways for simple tasks as well to build more complex applications:   

1. Interactively from the ROOT CLI
2. In C++ macros run by the ROOT interpreter
3. In C++ standalone programs

If you have worked with ROOT you will find these guidelines familiar.

## **1. Using CAESAR from the ROOT CLI **
CAESAR generates dictionaries for all relevant classes, including the `Img` class. This enables to use the CAESAR classes in the ROOT CLI. To do that you should put these lines in your `.rootlogon.C` file.   

    gSystem->Load("[path to CAESAR libImg.so]");  
    gROOT->ProcessLine(".include [path to CAESAR include dir]");    
    gInterpreter->AddIncludePath("[path to CAESAR include dir]");	 

The `.rootlogon.C` is loaded every time the ROOT console is started from Linux prompt. At this point you can use CAESAR inside ROOT. For example:

   //Open the ROOT console from Linux prompt
   $ root  

   // Inside the ROOT console
   Img* img= new Img("myimage","myimage",100,0,100,100,0,100);//create a new image    
   img->FillPixel(1,1,10);//fill pixel 
   img->Draw("COLZ");//draw image  
   // etc etc...   

This is good for simple tasks or for drawing stuff. For more complex tasks, you should actually write macros or higher level classes/applications using CAESAR API, like it is briefly discussed below and done in the provided examples in the Tutorial section.   

## **2. Using CAESAR from the ROOT CLI **