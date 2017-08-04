# **Frequently Asked Questions (FAQ) about CAESAR**
Below some of the questions you might have in mind when using CAESAR.

**1. _Why does CAESAR uses the ROOT framework?_**   
I know ROOT is not very much used in the Astronomy domain but it is extensively used in considerably bigger physics communities, e.g. High-Energy Nuclear Physics (e.g. LHC, Fermilab experiments, ...), and Astrophysics (Auger, HESS, Magic, CTA, Neutrino physics, ...) domains. I adopted ROOT as CAESAR can be potentially used also in other domains other than Astronomy and also because of my HEP background.   

**2. _What operating systems are supported?_**   
CAESAR is specifically developed for Linux OS. It was used on Ubuntu and RedHat distributions. In principle it should be usable also in MacOS as all external dependencies (ROOT, OpenCV, boost, ...) are supported in MacOS. For this you will need to manually modify the CAESAR Makefile. No support for Windows OS is available and never will be.    

**3. _What about Python support?_**   
I know astronomers love python...CAESAR is developed in C++ and for this version you need to use it as it is. I used C++ for both personal preference, to re-use existing code and for performance reason. There is a plan however for the new CAESAR version to use the PyROOT interface to allow usage of ROOT and CAESAR classes in python.   