- Fix middle bit bug during marker identification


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
