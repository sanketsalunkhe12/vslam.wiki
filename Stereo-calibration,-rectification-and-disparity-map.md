## Stereo calibration:

Stereo calibration is performed to estimate the intrinsic and extrinsic parameters of the stereo camera system. It gives the transformation between the right and left camera, which will be used in rectification. Currently [kalibr](https://github.com/ethz-asl/kalibr/wiki) package is used to find these calibration parameters. 

If want to perform calibration without kalibr follow the steps below:
1. Perform individual intrinsic calibration for both the cameras using cv::calibrateCamera method with a checkerboard.
2. Perform extrinsic calibration with fixed intrinsic parameters to find out the transformation using the cv::stereoCalibrate method with the cv::CALIB_FIX_INTRINSIC flag.


## Stereo rectification:

Stereo rectification is the process that transforms a pair of stereo images into a common coordinate system where the **epipolar line becomes parallel to the horizontal axis**. i.e. the Y-coordinate becomes the same for both images. It ensures that corresponding points in the left and right images lie on the same scanline. It also removes the vertical disparities.  

The rectification is done using the cv::stereoRectify method. It gives the projection matrix which will be used for remapping the left and right image to become parallel epipolar geometry. 

## Disparity map:
