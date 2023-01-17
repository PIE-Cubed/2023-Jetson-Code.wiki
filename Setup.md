<h1> Setting up the Jetson Nano </h1>
<p>
    Before setting up the Jetson, it is important to note that the Jetson Nano runs on a modified version of Ubuntu. As such, normal Ubuntu installation instructions cannot be used to set this system up.
</p>

</br>

<h2> Setup Materials </h2>
<p>
    To set up the Jetson you will need:
    <ul>
        <li>A Computer</li>
        <li>A 64GB microSD card</li>
        <li>A microSD card to USB adapter</li>
        <li>A Micro-USB Power Supply capable of delivering 5 Volts @ 2 Amps</li>
        <li>A Keyboard and Mouse</li>
        <li>A Monitor</li>
    </ul>
</p>

</br>

<h2> Setup Procedure </h2>
<h3> Before the Boot: </h3>
<p>
    <ol>
        <li>Download <a href="https://www.balena.io/etcher/" target="_blank">balenaEtcher</a> and follow the setup instructions</li>
        <li>Download the <a href="https://github.com/Discombobulated88/Xubuntu-20.04-L4T-32.3.1/releases/download/v1.0/Xubuntu-20.04-l4t-r32.3.1.tar.tbz2">Xubuntu Jetson Nano Image</a></li>
        <li>Flash the image to the microSD card using balenaEtcher</li>
        <ul>
            <li>Note: This process will take about 10 minutes</li>
        </ul>
        <li>After the flash is complete, eject the microSD</li>
        <li>Insert the microSD card (with system image written to it) into the slot on the underside of the Jetson Nano's heat sink</li>
        <li>Connect the display, mouse, and keyboard to the Jetson</li>
        <li>Connect the Micro-USB power supply or DC power supply, which will power on the Jetson and boot it automatically</li>
        <li>A green LED next to the Micro-USB connector will light as soon as the Jetson powers on</li>
    </ol>
</p>

<h3> System Setup </h3>
<p>
    <ol>
        <li>Review and accept the Jetson EULA</li>
        <li>Select system language, keyboard layout, and time zone</li>
        <li>Create username, password, and computer name</li>
        <li>Use the maximum size allowed when setting the APP partition size</ol>
    </ol>
</p>

<h3> Upgrade to 22.04 </h3>
<p>
    <ol>
        <li>Open terminal emulator from the icon in the top left</li>
        <li>Run the following commands in order:</li>
    </ol>
    <ol>

        wget http://ports.ubuntu.com/pool/main/libf/libffi/libffi6_3.2.1-8_arm64.deb && sudo apt install ./libffi6_3.2.1-8_arm64.deb
</ol>
    <ol>

        sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
</ol>
    <ol>

        sudo apt remove firefox -y
</ol>
    <ol>

        sudo update-manager -c -d
</ol>
    <ul>
        Notes:
        <ul>
            <li>During the update process, several prompt will appear on screen.</li>
            <ul>
                <li>For the first prompt about the system configuration, choose to keep the old one</li>
                <li>For the second prompt about firefox, confirm that you would like to install it but prepare for the install to fail</li>
            </ul>
        </ul>
    </ul>
</p>

<h3> Install the Required Packages </h3>
<p>
    <ol>
        <li>Open terminal emulator from the icon in the top left</li>
        <li>Run the following commands in order:</li>
    </ol>
    <ol>

        sudo dpkg --remove --force-reinstreq firefox firefox-locale-en snap
</ol>
    <ol>

        sudo dpkg --purge firefox
</ol>
    <ol>

        sudo apt install python3 python3-dev python3-pip python3-pil python3-smbus git cmake ninja-build -y
</ol>
    <ol>

        pip install -U pip setuptools wheel
</ol>
    <ol>

        pip install transforms3d opencv-contrib-python pupil-apriltags
</ol>
    <ol>

        pip install --find-links https://tortall.net/~robotpy/wheels/2023/raspbian/ wpilib robotpy-hal robotpy-halsim-gui robotpy-installer robotpy-wpilib-utilities robotpy-wpimath robotpy-wpinet robotpy-wpiutil robotpy robotpy-cscore robotpy-apriltag
</ol>
    <ul>
        Notes:
        <ul>
            <li>After running the dpkg commands, all possible web browsers will be uninstalled</li>
            <li>The robotpy install will take a <strong>VERY</strong> long time (about four hours)</li>
        </ul>
    </ul>
</p>

<h3> Aquire the Best IDE: </h3>
<p>
    <ol>
        To download the best IDE for arm64, run the following commands:
    </ol>
    <ol>

        wget -O code_arm64.deb https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-arm64
</ol>
    <ol>

        sudo apt install ./code_arm64.deb
</ol>
    <ol>
        VSCode should now be available in the apps drawer and the Python extension can be easily installed from the extension menu.
    </ol>
</p>

<h3> Clone the Repositories: </h3>
<p>
    <ol>
        Run the following command:

        cd && cd Documents/
</ol>
    <ol>

        git clone https://github.com/PIE-Cubed/2023-Jetson-Code && git clone https://github.com/PIE-Cubed/2023-Jetson-Code 2023-Jetson-Code-Test
</ol>
    <ol>
        Once these reopsitories have been cloned, enter VSCode, navigate to the source control tab, click on the three dots in the top right, select the checkout to... option, and click on origin/testing. This will switch the 2023-Jetson-Code-Test folder to contain the devlopment branch for the Jetson Code repository.
    </ol>
</p>

</br>

<h2> Finished! </h2>
<p>
    Congratulations! Your Jetson Nano should now be set up with a Xubuntu 22.04, Python 3.10, and all the required packages to to run our custom April Tags detection.
</p>