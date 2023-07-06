## Stereo calibration:

Stereo calibration is performed to estimate the intrinsic and extrinsic parameters of the stereo camera system. It gives the transformation between the right and left camera, which will be used in rectification. Currently [kalibr](https://github.com/ethz-asl/kalibr/wiki) package is used to find these calibration parameters. 

If want to perform calibration without kalibr follow the steps below:
1. Perform individual intrinsic calibration for both the cameras using cv::calibrateCamera method with a checkerboard.
2. Perform extrinsic calibration with fixed intrinsic parameters to find out the transformation using cv::stereoCalibrate method with the cv::CALIB_FIX_INTRINSIC flag.


## Stereo rectification:


## Disparity map:
