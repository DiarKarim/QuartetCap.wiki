Welcome to the QuartetCap wiki!

This document describes how to use this software to simultaneously record motion capture and audio data using Qualisys MoCap system and a USB microphone (tested with the BlueJeti mic). 

The easiest way to use this software is via the latest executeable (1). Another, more complicated way of using this software is via the Unity editor (2). We will describe how to use the software using both methods:

**1. Latest executeable option **
* Make sure the accompanying Qualisys project is loaded and running via QTM v2.16 in the background
1. Locate the latest executable of this software
2. Double click on the executable
3. From the dropdown menu at the bottom of the app's window, select the setup type
4. Type in the appropriate input fields the path to the chosen data storage directory, a trial name and the trial duration
5. Hit the "Start Trial" button to get started. 

**2. Unity editor option **
* Make sure the accompanying Qualisys project is loaded and running via QTM v2.16 in the background
1. Make sure Unity Edior version 2020.3.7f1 is installed
2. In Unity Hub, if not already loaded, add the QuartetCap Unity project to the list of Projects and open it
3. Once loaded in the Unity Editor, press the play button at the top and follow the instructions as stated in the previous section (1. Latest executable option) 

Of course, with the Unity editor option, one has the ability to modify the project. The most relevant game objects and scripts are, in order of importance:
1. ExperimentManager -> ExperimentScript.cs
2. MoCapManager