***
###  Charuco Project Status. Week #12
_Aug 23, 2015_

This week I have been working on finishing the project: revising code, documentation, style, etc.

I have already submitted the final evaluation questionnaire and I have done the final PR to opencv_contrib here:

https://github.com/Itseez/opencv_contrib/pull/346

I have also recorded a demo video:

http://youtu.be/f1LCDsPjobo

As a summary of the project, I have implemented the aruco module for OpenCV. This module is a reimplementation of the ArUco library although it includes some new features such as the Charuco boards.

The main functionalities of the module are:

- Detection of square fiducial markers (aka augmented reality markers).
- Pose estimation from single markers and board/set of markers.
- Detection of highly accurate Charuco corners (Chessboard + Aruco board).
- Camera calibration using both, Aruco boards and Charuco boards.
- Diamond marker detection (small 3x3 charuco boards).

And it also includes:
- Functions for visualization
- Functions to create markers and boards images
- Working samples
- Doxygen documentation
- Tutorials
- Unit tests


***
###  Charuco Project Status. Week #12
_Aug 17, 2015_

Main changes during this week:

- The detection performance for Charuco Diamond markers has been improved considerably with the new implementation.
(See last plot in https://docs.google.com/document/d/1ifhMa1JS8nImcI4Ebd4xQdfmI27DljA-mG-_ylTcArs/)

- The parallelized implementation has been adapted from OpenMP to cv::parallel_for_

- Unit tests have been finished.

There are about 10 days until the end of the GSoC. In these days I will be working on completing and finishing tutorials, code comments, code style, fixing warnings, etc. In short, I will work in getting everything ready for the final PR.
I will also make the demo video for OpenCV GSoC 2015 Movie.


***
###  Charuco Project Status. Weeks #10 and #11
_Aug 11, 2015_

This is the report for the last two weeks.

Main changes:

- I have been working on speeding up the and paralelizing most of the functionalities. The performance improvements are quite significant. 

This is a performance report with the results before and after the changes:

https://docs.google.com/document/d/1ifhMa1JS8nImcI4Ebd4xQdfmI27DljA-mG-_ylTcArs/

Diamond marker detection still need to be improved.

The paralelization is right now implemented using OpenMP. It should be adapted to cv_paralel_for.

- ArUco and Charuco detection have been tested using an ABB robotic arm to evaluate the detection under different camera velocities.

Sample video recorded during one test:

https://www.youtube.com/watch?v=ICGMUmEc4F4

Results report:

https://docs.google.com/document/d/1LeFxebP_o67ITpaJ0La4a2tsJc4H7W_ew_9ldST-c6s

In general, the error in comparison to the ground truth trajectories are quite good (below 1 mm). The Charuco boards obtain better results that standard aruco boards.

For the higher velocities, marker are hardly detected due to the high degree of blurring.

- The dictionary part of the code has been modified in order to allow both, predefined and user-generated dictionaries.

Main TODOs for next week:
- Speed up diamond detection
- Adapt paralization to cv_paralel_for
- Finish unit tests


***
###  Charuco Project Status. Week #9
_Jul 29, 2015_

This week I have been working on:

- Finish ChArUco Diamond (previously known as Super-ChArUco markers) detection. Performance has been increased and some bugs corrected. The cpp sample including an example to use one of the diamond id as a indicator of marker scale.
- Tutorials have been finished too.
- I have also worked on detecting markers in high distorted images. With the fisheye len I am using, the detection is working without problem with the same standard parameters, although the degree of distortion is not too high.
- I have also tested with higher degrees of distortion producing it synthetically. In this case the detection rate is degraded because errors occur in the bit extraction step. Thus, I have implemented a special bit extraction process to deal with this problem. However, also it shows some improvements, the results are not really remarkable.

Main TODOs for next week:
- Start speed up and paralelization
- Do tests with moving camera
- Continue with unit tests


***
###  Charuco Project Status. Week #8
_Jul 20, 2015_

This week I have been working on:

- Fixing Charuco Diamond problems
- Writing tutorials for the module

The Charuco Diamond still needs some improvements.

Main TODOs for next week:
- Finish tutorials
- Do fisheye tests
- Movement tests


***
###  Charuco Project Status. Week #7
_Jul 13, 2015_

This week I have started with the Charuco Diamond markers. The detection works but there are still some bugs that need to be fixed.

I have also analyzed in more detail the marker detection times to look for bottlenecks and possible improvements.


Main changes during this week:
- Start Charuco Diamond detection
- Start writing tutorial
- More deep performance and some improvements.
- Planning movement and fisheye camera tests


Main TODOs for next week:
- Finish Charuco Diamond detection
- Write more tutorials
- Fisheye lens should arrive
- If posible, movement camera tests


***
###  Charuco Project Status. Week #6
_Jul 5, 2015_

This week I have implemented a "refind strategy" to detect missing markers based on those already detected. 
I have also done more timing tests and we have concluded the process needs to be faster.
Other minor changes and more tests have been implemented.

Main changes during this week:
- Unify interpolation methods for charuco corners in a single function
- Implement refind strategy
- More time performance evaluations
- Start planning moving-camera evaluations (with a robotic arm)
- Find fish-eye lens for tests
- More code tests implemented


Main TODOs for next week:
- Start with Charuco Markers
- Write tutorials
- Implement more tests
- Analyze times per step and try to optimize
- Continue planning moving-camera and fish-eye tests



***
###  Charuco Project Status. Week #5
_Jun 28, 2015_

This week I have done several tests to evaluate the detection of Charuco corners.
I have tried with different cameras (with different distortion) to study how the system manages distortion and what is the best method for interpolating Charuco corners.

The main conclusion is that the method based on global homography does not handle distortion well (this was expected). The other two alternatives (local homography and approximated calibration) are very similar and work quite well, with a jitter below 0.05 pixels in general.

Also, I have been testing the time performance. For instance, using a single core of an Intel i3, the system takes about 15-20 ms/frame to detect Charuco corners. Paralelization to speed up the process would be interesting in the future.

A PR to the Itseez/opencv_contrib repository has been done for the Midterm evaluation:
https://github.com/Itseez/opencv_contrib/pull/285

Main changes during this week:
- Charuco corner jitter experiments
- Charuco corner detection time experiments
- First tests implemented
- Smarter corner detection: only corners near detected markers are considered.
- Midterm PR.
- Midterm evaluation.
- Fix compilation in windows.
- Other minor improvements and bugs fixed

Main TODOs for next week:
- Set default method for interpolation in Charuco part
- Do more time performance experiments
- Implement more tests
- Evaluate detection with moving camera
- Try to get fish-eye lens to make more evaluations
- Start writing tutorials
- Start with "Super-Charuco" marker detection.



***
###  Charuco Project Status. Week #4
_Jun 22, 2015_

This week, I have implemented the functionalities for pose estimation and camera calibration using Charuco boards, including the respetive samples.

One of the main step is the interpolation of the Charuco corners from the marker corners. Right now we consider 3 different alternatives:
- Using a global homography from all marker corners.
- Using a local homography, so that the interpolation of each Charuco corner is only based on the surrounding markers.
- Doing an approximated calibration using the marker corners, and then reproject the Charuco corners to the image.

The main difference of each posibility is how the image distortion is handle. I need to keep testing to decide which alternative is better.

I have also recorded some videos to show examples of the current status of the project:
- Single markers detection and pose estimation:
http://youtu.be/prVkGaFWoIY
- Grid Board detection and pose estimation:
http://youtu.be/vAu2WyJz4Eg
- Charuco Board detection and pose estimation (using approximated calibration):
http://youtu.be/Ka0G3e7hHHI
- Comparison betweeen the three interpolation alternatives:
http://youtu.be/QKR9rJqTL-A


Main changes during this week:
- Charuco pose estimation
- Charuco calibration
- Three alternatives for Charuco corners interpolation
- Create samples to draw boards for printing (grid and charuco boards)

Main TODOs for next week:
- Jittering and performance samples
- Add tests
- Try new cameras with different distortions
- Create Midterm PR


***
###  Charuco Project Status. Week #3
_Jun 14, 2015_

This week, I have been finishing some of the remaining features from previous weeks, making some changes proposed by Prasanna and, also, I have started with the Charuco Board functionalities.

Main changes during this week:
- A DetectorParameters class has been created including all the parameters for the marker detection process.
- The samples has been improved. Now camera parameters can be specify in a xml/yml file, in the same format produced by the opencv calibrateCamera sample. The marker detection parameters can also be specified in file.
- Added the datatypes GridBoard and CharucoBoard, which are derived from Board class, and represent specific types of boards.
- Added the functionalities to create a CharucoBoard board object and drawing it for printing.
- The dictionary representation has been changed to a simpler and faster one.
- The code style has been revised and corrected in all files.
- Other minor changes in interface, bug correction, etc

During the next week, I want to:
- Implement the functionalities for Charuco board detection and calibration.
- Create the sample to compare jittering and performance.
- Start creating tests.

Aruco TODOs:
- Add tests
- Add more predefined dictionaries

Charuco TODOs:
- Pose estimation using Charuco Boards
- Calibration using Charuco Boards
- Jittering and performance sample
- Create Charuco specific samples
- Add tests


***
###  Charuco Project Status. Week #2
_Jun 8, 2015_

This week, I have been making some changes to the Aruco integration, cleaning code, etc.
List of things that have been done:
- Custom dictionaries are disabled by now to make interface simpler. Right now only predefined dictionaries are allowerd
- Board class has been simplified.
- Function to perform camera calibration with aruco markers
- Fix middle bit bug during marker decodification
- Add doxygen comments
- Rejected candidates are now returned for further processing
- Revise and clean code, add comments, etc.
- Other minor changes in interface and functionalities.

After a conversation with Prasanna, he suggested some new ideas:
- Define a class to store all the marker detection parameters. This parameters should be easily modified in the samples program without recompiling, for instance parsing them in a xml/yml file.
- Create samples to test corner jittering and time performance, so we can compare chessboard detection with aruco and charuco detections.

During next week, I want to finish the remaining TODOs of Stage 1 and start with the Charuco boards (Stage 2).

Stage 1 TODOs:
- Jittering and performance sample.
- DetectorParameter class to specify marker detection parameters.
- Add tests
- Improve current samples with xml/yml support for camera parameters.
- Add more predefined dictionaries


***
###  Charuco Project Status. Week #1
_May 29, 2015_

The first stage, ArUco integration, is almost finished. The aruco module is now able to detect markers and boards and perform pose estimation.

The original aruco code has been reestructured and cleaned up (almost rewritten from zero), so the aruco module is simpler compared to the original library.

The main functions are defined in the aruco.hpp file:
- `detectMarkers()` performs the 2D detection of markers in the image.
- `estimatePoseSingleMarkers()` and `estimatePoseBoard()` performs the pose estimation for single markers or board respectively based on the previous marker detection from `detectMarkers()`.

Many of the parameters in the original aruco have been simplified. The only remaining parameters to perform a basic 2D marker detection are:
- Window size for the adaptative thresholding step.
- Minimum contour perimeter to be considered a marker candidate.
- Marker dictionary: define the marker codification. It is similar to the aruco HRM markers, so different codifications are allowed (different number of bits, error correction capabilities, etc). As it is a generic detection method, we can even detect other libraries markers (aruco original markers, artag, artoolkitplus, etc) if we provide their dictionaries.

Some dictionaries will be precompiled in the aruco module. Right now, I have included the original aruco dictionary so I can test with the aruco test videos.

I have also included methods for drawing marker and boards, for drawing detected markers in an image, draw axis from pose estimation, etc.
Some basic samples have been also included. The samples that include pose estimation are based on the aruco library test videos, so the camera parameters and board parameters are hardcoded. This should be changed in the future.

During the process, one opencv bug has been fixed: https://github.com/Itseez/opencv/pull/4071


Stage 1 TODOs:
- Clean code, revise style, add more comments, add documentation, add more cv_assets(), ...
- Add tests
- Improve samples.
- Function to perform camera calibration using basic aruco boards (this will be the base for the charuco calibration)
- Add more predefined dictionaries
- Add method for ditionary generation

***
Comments:
Prasanna: Good Progress!
###  ChArUco Project Starting Point
_May 10, 2015_

ChArUco calibration is one of the accepted projects in GSoC 15 for the OpenCV organization. The main goal consists in combining ArUco markers with the classic chessboard calibration to achieve an improved calibration process.

The progress and reports during the development will be posted on this wiki.

The main stages of the project are:

1. Integration of ArUco marker and board detection.

2. ChArUco board detection and calibration.

3. ChArUco-based markers for camera pose.

4. Automatic and incremental camera calibration.

So we start with the first step, ArUco integration.

***

### Schedule:
    +-------------------+---------+-----------------------------------------+
    |  Date interval    | # Days  |               Activities                |
    +-------------------+---------+-----------------------------------------+
    |--- Community Bounding Period ---                                      |
    | [27 Apr – 25 May] |      28 | Discuss Project                         |
    +-------------------+---------+-----------------------------------------+
    |--- First Part ---                                                     |
    | [25 May – 8 Jun]  |      14 | Marker and Board detection              |
    | [8 Jun – 22 Jun]  |      14 | Charuco Board detection and calibration |
    | [22 Jun – 26 Jun] |       4 | Test, clean code, and create first PR   |
    | [26 Jun – 3 Jul]  |       7 | Mid-term evaluation                     |
    +-------------------+---------+-----------------------------------------+
    |--- Second Part ---                                                    |
    | [3 Jul – 13 Jul]  |      10 | Implement re-find strategy              |
    | [13 Jul – 27 Jul] |      14 | Charuco Diamons detection               |
    | [27 Jul – 10 Aug] |      14 | Automatic calibration program           |
    | [10 Aug – 21 Aug] |      11 | Fix bugs, clean code, etc, last PR.     |
    | [21 Aug – 28 Aug] |       7 | Submit code and final evaluation        |
    +-------------------+---------+-----------------------------------------+

