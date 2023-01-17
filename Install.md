<h1> Installation Process </h1>
<p>
    This page will guide you through the installation process for this software on different operating systems.
</p>

</br>

<h2> How to install on Linux </h2>
<p>
    On linux run the following commands in order from terminal:

    sudo apt install python3 python3-dev python3-pip python3-pil python3-smbus git cmake ninja-build
</p>
<p>

    pip install -U pip wheel setuptools
</p>
<p>

    pip install transforms3d opencv-contrib-python pupil-apriltags robotpy[apriltag]
</p>
<p>
    <strong>DO NOT</strong> run the script with root provledges as this will cause cmake and pip to install their packages in incorrect locations, breaking the dependencies of other packages.
</p>

</br>

<h2> How to install on Windows: </h2>
<p>
    Install <a href="https://www.python.org/downloads/release/python-3108/" target="_blank">Python 3.10.8</a> for Windows, being sure to add Python to PATH. Then, install the required packages using this command:</li>
    
    pip install transforms3d opencv-contrib-python pupil-apriltags robotpy[apriltag]
</p>