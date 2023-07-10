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