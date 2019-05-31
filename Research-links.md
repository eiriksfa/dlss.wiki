# Dataset:
Any relevant dataset, can compare the type of data, dimensions, data processing methods and how it has been collected/with what equipment.

### ScanNet 

Description: Dataset containing 2D (+Depth) and 3D data. Really large (2D RGB-D contains ≈2.5 million frames).

* [Documentation](http://kaldir.vc.in.tum.de/scannet_benchmark/documentation)
* [GitHub](https://github.com/ScanNet/ScanNet)
* [2D Semantic label benchmark](http://kaldir.vc.in.tum.de/scannet_benchmark/semantic_label_2d)
* [3D Semantic label benchmark](http://kaldir.vc.in.tum.de/scannet_benchmark/semantic_label_3d)

### Pascal2 / PASCAL Visual Object Classes / VOC

* [Webpage](http://host.robots.ox.ac.uk/pascal/VOC/voc2012/index.html)

### NYU Depth Dataset V2

* [Webpage](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html)

### Stanford 2D-3D-Semantics Dataset

* [Webpage](http://buildingparser.stanford.edu/dataset.html)

### SUN RGB-D: A RGB-D Scene Understanding Benchmark Suite

* [Webpage](http://rgbd.cs.princeton.edu/)



# Data Processing:

External files/documents that could be relevant when processing my data

* [Depth -> HHA](https://github.com/s-gupta/rcnn-depth/blob/master/rcnn/saveHHA.m)
* [Depth -> HHA, Python](https://github.com/JakubWojciechowski/rgbd-processor-python/blob/master/demo.py)


# RGB-D Semantic Segmentation:

### Descriptive webpages:

* http://www.lherranz.org/2018/10/17/rgbd-features/ / https://arxiv.org/pdf/1809.06269.pdf

### Depth-aware CNN for RGB-D Segmentation (2018):

Description: State of the art (?) research on RGB-D, use one of the models as baseline. They have models both for depth images and for HHA encoded depth data.

* [Paper](https://arxiv.org/pdf/1803.06791.pdf) 
* [GitHub](https://github.com/laughtervv/DepthAwareCNN)

### Learning Rich Features from RGB-D Images forObject Detection and Segmentation (2014):

Comment: Introducing (?) RGB-D and HHA for semseg

* [Paper](http://saurabhg.web.illinois.edu/pdfs/gupta2014learning.pdf)
* [Poster](http://saurabhg.web.illinois.edu/pdfs/rcnn-depth-poster.pdf)
* [GitHub (Matlab)](https://github.com/s-gupta/rcnn-depth)

### Cross Modal Distillation for Supervision Transfer (2015)

Comment: 'Paired' networks, 'continuation' from gupta2014learning

* [Paper](https://arxiv.org/pdf/1507.00448.pdf)
* [GitHub (Python/Matlab, Caffe)](https://github.com/s-gupta/fast-rcnn)

### Depth Not Needed - An Evaluation of RGB-D Feature Encodings for Off-Road Scene Understanding by Convolutional Neural Network (2018):

Comment: Discussing the 'efficiency' of depth data (and different types of depth data), 
Paper conclusion: 
>  Our results show that the additional information contained in stereo disparity can provide marginal improvement to CNN classification  performance  compared  to  standard  RGB images in this particularly challenging problem of off-road scene understanding. However, careful consideration of how this information is encoded is necessary, and in our case the combination of RGB data with each pixel’s height above ground plane was shown to give the best results. The performance gains demonstrated are small, however this  is  mostly  due  to  the  efficacy  of  the  existing  CNN architecture  at  classification  from  conventional  colour images (RGB), with results so good to begin with that it becomes ever harder to gain extra performance. This is counter to results such as those from Gupta et al [8] and Pavel et al [9], who claim that RGBD data provides significant improvements in CNN classification performance over  RGB  imagery.  This  demonstrates  that  while  depth information may improve CNN performance in an indoor object  detection  task,  it  is  of  limited  utility  in  the  more challenging  off-road  environment,  where  poorly  defined class boundaries and inconsistent object shape can hamper classification accuracy.

* [Paper](https://arxiv.org/ftp/arxiv/papers/1801/1801.01235.pdf)

### ENetDepth

Description: Fast net for RGB-D segmentation tasks
Original name: ENet: A Deep Neural Network Architecture forReal-Time Semantic Segmentation
The original was made for RGB (?)

* [Original Paper](https://arxiv.org/pdf/1606.02147.pdf)
* [GitHub](https://github.com/montrealrobotics/ENetDepth) (Modernized pytorch reimplementation)
* [Original GitHub](https://github.com/e-lab/ENet-training)

### AdapNet++ / SSMA

Description: Researchers from the university in Freiburg! New (Jan 2019)

* [Paper](https://arxiv.org/abs/1808.03833)
* [Website](http://deepscene.cs.uni-freiburg.de)
* [GitHub AdapNet](https://github.com/DeepSceneSeg/AdapNet-pp)
* [GitHub SSMA](https://github.com/DeepSceneSeg/SSMA)

### FuseNet: Incorporating Depth into Semantic Segmentation via Fusion-Based CNN Architecture (2018)

RGB-D Semantic segmentation with Fusion-based CNN Architecture

* [Paper](https://link.springer.com/chapter/10.1007/978-3-319-54181-5_14)
* [Website](https://hazirbas.com/projects/fusenet/)
* [GitHub](https://github.com/MehmetAygun/fusenet-pytorch)



# RGB - Point Cloud

### Minowski Engine / 4D Spatio-Temporal ConvNets: Minkowski Convolutional Neural Networks

Description: State of the art engine and models for segmentation using rgb point clouds.

[Paper](https://arxiv.org/pdf/1904.08755.pdf)
[GitHub](https://github.com/StanfordVL/MinkowskiEngine)
