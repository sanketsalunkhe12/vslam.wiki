## Feature Detection:

Visual-Inertial SLAM is an implementation of Feature-based SLAM instead of Direct SLAM. There are multiple ways to extract features and create their descriptor vector. 

The list of some feature detectors algorithms are:
1. Harris corner detector
2. FAST (Feature from Accelerated Segment Test)
3. **ORB (Oriented FAST and Rotated BRIEF)**

The list of some feature descriptor algorithms are:
1. SIFT Descriptor
2. SURF Descriptor
3. **ORB Descriptor**

In this implementation, we use the ORB detector and ORB descriptor features. This is implemented in the [feature_detection.cpp](https://github.com/sanketsalunkhe12/vslam/blob/main/src/feature_detection.cpp) file.

Apart from just the detection of features, we are also distributing these features homogeneously in the whole image. For such homogeneous spatial keypoint distribution, adaptive non-maximal suppression algorithms is implemented inside [ssc_anms.hpp](https://github.com/sanketsalunkhe12/vslam/blob/main/include/vslam/ssc_anms.hpp).  

Reference: [Homogenous spatial keypoint distribution](https://github.com/BAILOOL/ANMS-Codes/tree/master) [paper](https://www.researchgate.net/publication/323388062_Efficient_adaptive_non-maximal_suppression_algorithms_for_homogeneous_spatial_keypoint_distribution)

## Feature tracking:

Once features are detected in each frame, the next task is to track those features frame by frame which will be used to find camera pose by each frame. The KLT tracker is implemented to track these features. [cv::calcOpticalFlowPyrLK](https://docs.opencv.org/3.4/dc/d6b/group__video__track.html#ga473e4b886d0bcc6b65831eb88ed93323:~:text=void%20cv%3A%3A-,calcOpticalFlowPyrLK) is used to implement the KLT tracker. Based on the status of each feature tracking key points get sorted. These tracked features are then passed through RANSAC to remove any outliers during feature tracking. [cv::findFundamentalMat](https://docs.opencv.org/3.4/d9/d0c/group__calib3d.html#gae420abc34eaa03d0c6a67359609d8429) is used to implement a RANSAC which will generate a mask for each tracked feature to determine as an outlier or not. 

Finally, at the end, we get a tracked feature from frame by frame which will be used for camera pose estimation. 

The implementation of feature tracking is done in [feature_tracking.cpp](https://github.com/sanketsalunkhe12/vslam/blob/main/src/feature_tracking.cpp) file. 