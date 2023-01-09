<h1>
    Installation Process
</h1>
<p>
    This page will guide you through the installation process for this software on different operating systems.
</p>

</br>

<h2>
    How to install on Linux
</h2>
<p>
    From the 2023-Jetson-Code repository, download the <a href="https://github.com/PIE-Cubed/2023-Jetson-Code/blob/main/Install.sh">Install script</a> and run it from terminal using the command:
    
    sh Install.sh
</p>
<p>
    <strong>DO NOT</strong> run the script with root provledges as this will cause cmake and pip to install their packages in incorrect locations, breaking the dependencies of other packages.
</p>

</br>

<h2>
    How to install on Windows:
</h2>
<p>
    Install <a href="https://www.python.org/downloads/release/python-3108/">Python 3.10.8</a> for Windows, being sure to add Python to PATH. Then, to install the required packages, use this command:</li>
    
    pip install opencv-contrib-python robotpy transforms3d pupil-apriltags
</p>