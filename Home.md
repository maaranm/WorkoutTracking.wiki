# Goal
The goal of this project is to develop a workout form tracker and coach based on the path of barbells and dumbbells.

# How to Run the Program
> ## Dependencies
> * Python3
> * OpenCV
> * imutils
> * numpy

Once the dependencies are installed navigate to the directory with the python file in Command Prompt or Terminal and run the file with 
`python AlgorithmTester.py`

By default this will use the webcam and run using the kcf tracking algorithm. To specify a video input use the `-v` flag and to specify the tracker use the `-t` flag.

Once the program is running press s to select the object using the cursor and hit enter once selected. Use q to exit the program while it is running.

# Current Progress
KCF, CSRT and MedianFlow have all been tested and it has been determined that CSRT provides the best tracking results both in real-time and on pre-recorded videos for this application. Moving forward this is the algorithm that will be used.
[Video Demonstraction of Current Progress](<iframe width="560" height="315" src="https://www.youtube.com/embed/wm1UAulhDWU" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>)

# Next Steps
> ## Next Commit
> * Calculate barbell/dumbbell velocity to find peak output locations
> * Determine when the barbell path deviates from regular path

>## Long Term
> * Automatically detect barbell/dumbbell to start tracking without need to select ROI
> * Select exercise with pre-determined barbell/dumbbell path
> * Identify when barbell/dumbbell deviates from above selected path and give users feedback 