<h1>
    Package Overview
</h1>
<p>
    This repository uses five main Python packages. This page aims to give a little detail on all of them and their uses.
</p>

</br>

<h2>
    Pupil Apriltags
</h2>
<p>
    Pupil Apriltags contains Python bindings for the Apriltags3 library developed by AprilRobotics.
</p>
<p>
    We will be using Pupil Apriltags to find the tags in an image and to extract the tag number, center position, rotation matrix, translation vectors, decision margin, hamming, and pose estimation error.
</p>

</br>

<h2>
    OpenCV Python (Contributor Distribution)
</h2>
<p>
    OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library built to provide common infrastructure for computer vision applications. This package is the go-to for all computer vision applications and integrates nicely with the other packages used in this repository. We are specifically using the contributor distribution to gain access to the ArUcO module and the Rodrigues fucntion, useful tools to have for Pose3d estimation.
</p>
<p>
    We will be using OpenCV to get a stream from the webcam, calibrate that stream to adjust for lense distortion, and draw on that stream to show the Pose3d box and axes.
</p>

</br>

<h2>
    NumPy
</h2>
<p>
    NumPy is the fundamental package for scientific computing in Python. It provides a multidimensional array object, various derived objects (such as masked arrays and matrices), and methods to perform on arrays , including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation, and much more.
</p>
<p>
    We will be using NumPy to recieve the outputs from OpenCV and manipulate our data to be in a format we can use.
</p>

</br>

<h2>
    RobotPy
</h2>
<p>
    RobotPy is a Python version of all the WPILib software. It includes python implementations for most of the major functions in the WPILib libraries.
</p>
<p>
    We will be using RoboPy to send data to our RoboRio and stream camera feeds to SmartDashboard.
</p>

</br>

<h2>
    Transforms3d
</h2>
<p>
    Transforms3d is a package that converts data between various geometric transformations.
</p>
<p>
    We will be using Transforms3d to convert the 4 x 3 Pose matrix into an array of Euler Angles (roll, pitch, and yaw).
</p>