## Stereo calibration:

Stereo calibration is performed to estimate the intrinsic and extrinsic parameters of the stereo camera system. It gives the transformation between the right and left camera, which will be used in rectification. Currently [kalibr](https://github.com/ethz-asl/kalibr/wiki) package is used to find these calibration parameters. 

If want to perform calibration without kalibr follow the steps below:
1. Perform individual intrinsic calibration for both the cameras using [cv::calibrateCamera](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html#ga3207604e4b1a1758aa66acb6ed5aa65d:~:text=%5B1/2%5D-,double%20cv%3A%3AcalibrateCamera,) method with a checkerboard.
2. Perform extrinsic calibration with fixed intrinsic parameters to find out the transformation using the [cv::stereoCalibrate](https://docs.opencv.org/3.4/d9/d0c/group__calib3d.html#ga91018d80e2a93ade37539f01e6f07de5:~:text=%5B1/2%5D-,double%20cv%3A%3AstereoCalibrate,) method with the cv::CALIB_FIX_INTRINSIC flag.


## Stereo rectification:

Stereo rectification is the process that transforms a pair of stereo images into a common coordinate system where the **epipolar line becomes parallel to the horizontal axis**. i.e. the Y-coordinate becomes the same for both images. It ensures that corresponding points in the left and right images lie on the same scanline. It also removes the vertical disparities.  

The rectification is done using the [cv::stereoRectify](https://docs.opencv.org/3.4/d9/d0c/group__calib3d.html#ga617b1685d4059c6040827800e72ad2b6:~:text=void%20cv%3A%3AstereoRectify) method. It gives the projection matrix which will be used for remapping the left and right image to become parallel epipolar geometry. 

Once we get a projection matrix that defines the transformation then we can create a mapping for stereo pair using the [cv::initUndistortRectifyMap](https://docs.opencv.org/3.4/da/d54/group__imgproc__transform.html#ga7dfb72c9cf9780a347fbe3d1c47e5d5a:~:text=void%20cv%3A%3A-,initUndistortRectifyMap,) function. This mapping will help to transform each captured stereo image pair to convert into rectified image pair which will give better disparity. This conversion from a normal stereo image to rectified stereo image pair can be done using the cv::remap function with calculated mapping parameters.

## Disparity map:

To estimate the depth of the image point, disparity plays an important role. It computes the pixel-wise differences in horizontal position between corresponding points in the left and right images. For calculating disparity we require rectified images which we calculated in the previous step. The block matching algorithm is used to find this correspondence and finally generate a disparity map for the complete image. OpenCV class [cv::StereoBM](https://docs.opencv.org/3.4/d9/dba/classcv_1_1StereoBM.html) and [cv::StereoSGBM](https://docs.opencv.org/3.4/d2/d85/classcv_1_1StereoSGBM.html) helps to find the disparity map.

The list of parameters that affect the output disparity map given to these class objects are:
1. **num_disparity**: It determines the number of disparity levels and affects the quality and accuracy of the generated disparity map. It defines the maximum disparity range that the algorithm will search for correspondences between the two images. A larger value for num_disparity expands the range of disparities that the algorithm will consider, allowing for more accurate disparity estimation and better depth perception but also increasing the computational complexity. 

2. **block_size**: It determines the size of the matching block which refers to a small neighborhood of pixels in the left image that is compared with corresponding blocks in the right image. A larger block_size encompasses more pixels, providing a broader context for matching, but it may also result in a loss of spatial resolution. Conversely, a smaller block_size allows for more fine-grained matching but may be sensitive to noise or local variations. For higher resolution images, a larger blockSize can be used conversely, lower resolution images may require a smaller blockSize.

3.  **p1 and p2**: These control smoothness of the disparity map. The p2>p1 condition should be followed and the larger the values are, the smoother the disparity. 

The other parameters are implemented using [visual_slam_param.yaml](https://github.com/sanketsalunkhe12/vslam/blob/main/config/visual_slam_param.yaml) file.

The implementation of all these parts is done in [stereo.cpp](https://github.com/sanketsalunkhe12/vslam/blob/main/src/stereo.cpp) file. Check for more details.