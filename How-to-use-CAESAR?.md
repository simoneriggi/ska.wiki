# **How to use CAESAR?**

I managed to build the project with success and now what should I do?   
CAESAR library is built upon the ROOT framework and can be used in Linux OS (in principle usable also in MacOS but not tested) in different ways for simple tasks as well to build more complex applications:   

1. Interactively from the ROOT CLI
2. In C++ macros run by the ROOT interpreter
3. In C++ standalone programs

If you have worked with ROOT you will find these guidelines familiar.

## **1. Using CAESAR from the ROOT CLI**
CAESAR generates dictionaries for all relevant classes, including the `Img` class. This enables to use the CAESAR classes in the ROOT CLI. To do that you should put these lines in your `.rootlogon.C` file.   

    gSystem->Load("[path to CAESAR libImg.so]");  
    gROOT->ProcessLine(".include [path to CAESAR include dir]");    
    gInterpreter->AddIncludePath("[path to CAESAR include dir]");	 

Additionally add CAESAR library (_libImg.so_) and dictionary path (_ClassDictionary_rdict.pcm_) to your LD_LIBRARY_PATH environment variable:
    
    //e.g. for Bash shell
    export LD_LIBRARY= $LD_LIBRARY_PATH:[path-to-CAESAR-lib]:[path-to-CAESAR-dict-file]

The `.rootlogon.C` is loaded every time the ROOT console is started from Linux prompt. At this point you can use CAESAR inside ROOT. For example:

    
    //Open the ROOT console from Linux prompt
    $ root   

    // Inside the ROOT console    
    root [0] Img* img= new Img("myimage","myimage",100,0,100,100,0,100);//create a new image      
    root [1] img->FillPixel(1,1,10);//fill pixel (1,1) with a bincontent=10   
    root [2] img->Draw("COLZ");//draw image    
    // etc etc...     
    

This is good for simple tasks or for drawing stuff. For more complex tasks, you should actually write macros or higher level classes/applications using CAESAR API, like it is briefly discussed below and done in the provided examples in the Tutorial section.   

## **2. Using CAESAR in ROOT macros**
ROOT macros are simply C/C++ code run by the ROOT interpreter. Once you have followed the configuration steps illustrated in the previous paragraph you should be able to run a macro using CAESAR objects in ROOT. Let's prepare a simple macro (file named _MyMacro.C_) below:   
    
    
    //== MyMacro.C ==    
    #include <Img.h> //needed when compiling the macro     
     
    void MyMacro() 
    {     
       Img* img= new Img("myimage","myimage",100,0,100,100,0,100);//create a new image       
       img->FillPixel(1,1,10);//fill pixel (1,1) with a bincontent=10    
       img->Draw("COLZ");//draw image    
       // etc etc...     
    }    
     

To execute this macro in ROOT you can do the following:

    //Run from Linux prompt
    $ root MyMacro.C

    //Run from the ROOT prompt
    root [0] .x MyMacro.C

    //Compile the macro and run from the ROOT prompt
    root [0] .L MyMacro.C+
    root [1] MyMacro()

We refer the reader to the ROOT manual for more details on running macros, passing arguments to them, etc.

## **3. Using CAESAR in C++ applications**
To use CAESAR library in your C++ application you just need to add the CAESAR headers (in the _include_ directory) in your compilation and link against CAESAR library (_libImg.so_). Let's prepare a simple C++ program (file named _MySimpleApplication.cc_:   

    #include <Img.h>
    #include <TApplication.h>//if you need to draw in ROOT canvas

    int main(int argc, char **argv) 
    {      
      //Needed if you want interactivity and draw in ROOT (not needed for batch applications)    
      TApplication* app= new TApplication("Application", 0, 0);
       
      Img* img= new Img("myimage","myimage",100,0,100,100,0,100);//create a new image    
      img->FillPixel(1,1,10);//fill pixel (1,1) with a bincontent=10
      img->Draw("COLZ");//draw image  
      
      //This will draw the image and suspend execution (remove in batch apps)
      app->Run();
       
      return 0;
    }
    
Now compile and execute the program:

    $ g++ -std=c++11 -g -o MySimpleApplication MySimpleApplication.cc -I`root-config --incdir` `pkg-config $OPENCV_DIR/lib/pkgconfig/opencv.pc --cflags` -I[path-to-CAESAR-headers] `root-config --libs` `pkg-config $OPENCV_DIR/lib/pkgconfig/opencv.pc --libs` -L[path-to-CAESAR-lib-dir] -lImg    
    $ ./MySimpleApplication    

That's it! See the Tutorial section for more examples.