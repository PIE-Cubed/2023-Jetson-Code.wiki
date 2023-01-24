<h1> Setting up the Jetson Nano </h1>
<p>
    Before setting up the Jetson, it is important to note that the Jetson Nano runs on a modified version of Ubuntu. As such, normal Ubuntu installation instructions cannot be used to set this system up.
</p>

</br>

<h2> Setup Materials </h2>
<p>
    To set up the Jetson you will need:
    <ul>
        <li>A Windows or Linux Computer</li>
        <li>A 64GB micro SD card</li>
        <li>A micro SD card to USB adapter</li>
        <li>A Micro-USB Power Supply capable of delivering 5 at least 5W of power, but 5 Volts @ 2 Amps is preferred</li>
        <li>A Keyboard and Mouse</li>
        <li>A Monitor</li>
    </ul>
</p>

</br>
</br>

<h2> Setup Procedure </h2>
<h3> Before the Boot: </h3>
<p>
    <ol>
        <li>Download <a href="https://www.balena.io/etcher/" target="_blank">balenaEtcher</a> and follow the setup instructions</li>
        <li>Download the <a href="https://github.com/Discombobulated88/Xubuntu-20.04-L4T-32.3.1/releases/download/v1.0/Xubuntu-20.04-l4t-r32.3.1.tar.tbz2">Xubuntu Jetson Nano Image</a></li>
        <li>Download <a href="" target="_blank">7-Zip</a> </li>
        <li>Extract the .tbz2 file using 7-Zip to reveal the contained .tar file</li>
        <li>Extract the .tar file using 7-Zip to reveal the continued .img file</li> 
        <li>Flash the .img file to the micro SD card using balenaEtcher</li>
        <ul>
            <li>Note: This process will take about 10 minutes</li>
        </ul>
        <li>After the flash is complete, eject the micro SD</li>
        <li>Insert the micro SD card (with system image written to it) into the slot on the underside of the Jetson Nano's heat sink</li>
        <li>Connect the display, mouse, and keyboard to the Jetson</li>
        <li>Connect the Micro-USB power supply or DC power supply, which will power on the Jetson and boot it automatically</li>
        <li>A green LED next to the Micro-USB connector will light as soon as the Jetson powers on</li>
    </ol>
</p>

</br>

<h3> System Setup </h3>
<p>
    <ol>
        <li>Review and accept the Jetson EULA</li>
        <li>Select system language, keyboard layout, and time zone</li>
        <li>Create username, password, and computer name</li>
        <li>Use the maximum size allowed when setting the APP partition size</ol>
    </ol>
</p>

</br>

<h3> Upgrade to 22.04 </h3>
<p>
    <ol>
        <li>Open terminal emulator from the icon in the top left</li>
        <li>Run the following commands in order:</li>
    </ol>
</p>
<p>

    wget -O libffi6.deb http://ports.ubuntu.com/pool/main/libf/libffi/libffi6_3.2.1-8_arm64.deb && sudo apt install ./libffi6.deb
</p>
<p>

    wget -O firefox.deb http://ports.ubuntu.com/pool/main/f/firefox/firefox_109.0+build2-0ubuntu0.20.04.1_arm64.deb
</p>
<p>

    sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
<p>

    sudo reboot
</p>
</p>
<p>

    sudo apt remove firefox -y
</p>
<p>

    sudo update-manager -c -d
</p>
<p>

    sudo reboot
</p>
<p>
    <ul>
        Notes:
        <ul>
            <li>While downloading Firefox it is possible that the download will fail because a new version was released. If this happens, visit <a href="http://ports.ubuntu.com/pool/main/f/firefox/" target="_blank">this site</a>, navigate to the bottom, copy the link of the most recent .deb file for arm64 Ubuntu 20.04, and replace the link being used.</li>
            <li>During the update process several prompt will appear on the screen. Most of them can be mindlessly clicked through, but there are two that cannot:</li>
            <ol>
                <li>The first involves the system configuration, when prompted opt to replace the old configuration</li>
                <li>The second involves Firefox, when the snap install fails click the option in the dialog box to continue</li>
            </ol>
        </ul>
    </ul>
</p>

</br>

<h3> Reinstall Firefox </h3>
<p>
    To make the execution of these commands easier, it is recommended that a web browser (specifically Firefox) be installed. To do this run the following commands in order:
    <ol>
        <li>Purge the broken snap install of Firefox</li>
    </ol>

    sudo dpkg --remove --force-remove-reinstreq firefox firefox-locale-en snap && sudo dpkg --purge firefox
</p>
<p>
    <ol start="2">
        <li>Install an outdated version of firefox to make copying these commands easier</li>
    </ol>

    sudo apt install ./firefox.deb -y
</p>
<p>
    <ol start="3">
        <li>Add the Firefox repository to the sources list</li>
    </ol>

    sudo add-apt-repository ppa:mozillateam/ppa
</p>
<p>
    <ol start="4">
        <li>Set make the .deb priority higher than the snap priority</li>
    </ol>

    echo '
    Package: *
    Pin: release o=LP-PPA-mozillateam
    Pin-Priority: 1001
    ' | sudo tee /etc/apt/preferences.d/mozilla-firefox
</p>
<p>
    <ol start="5">
        <li>Ensure that future updates install from the .deb file</li>
    </ol>

    echo 'Unattended-Upgrade::Allowed-Origins:: "LP-PPA-mozillateam:${distro_codename}";' | sudo tee /etc/apt/apt.conf.d/51unattended-upgrades-firefox
</p>
<p>
    <ol start="6">
        <li>Remove the outdated version and install the new one</li>
    </ol>

    sudo apt remove firefox -y && sudo apt install firefox -y
</p>

</br>

<h3> Add the Custom Nvidia libraries </h3>
<p>
    In the standard Jetson Nano image, Nvidia provides several libraries that accelerate OpenCV by utilizing the Jetson's GPU. Since we are using a custom image, these libraries are not present and need to be installed. With the following commands:
</p>
<p>
    <ol>
        <li>Download the zip files containing the libraries with the following commands:</li>
    </ol>

    wget https://github.com/PIE-Cubed/2023-Jetson-Code/raw/testing/Nvidia-Downloads/sources.list.d.zip
    wget https://github.com/PIE-Cubed/2023-Jetson-Code/raw/testing/Nvidia-Downloads/visionworks-repo.zip
    wget https://github.com/PIE-Cubed/2023-Jetson-Code/raw/testing/Nvidia-Downloads/visionworks-sfm-repo.zip
    wget https://github.com/PIE-Cubed/2023-Jetson-Code/raw/testing/Nvidia-Downloads/visionworks-tracking-repo.zip
    wget https://github.com/PIE-Cubed/2023-Jetson-Code/raw/testing/Nvidia-Downloads/cuda-repo-l4t-10-2-local.zip
</p>
<p>
    <ol start="2">
        <li>Unzip the repositories and add their public keys to aptitude</li>
    </ol>

    sudo unzip cuda-repo-l4t-10-2-local.zip -d /var/cuda-repo-l4t-10-2-local && sudo apt-key add /var/cuda-repo-l4t-10-2-local/*.pub
    sudo unzip visionworks-repo.zip -d /var/visionworks-repo && sudo apt-key add /var/visionworks-repo/GPGKEY
    sudo unzip visionworks-sfm-repo.zip -d /var/visionworks-sfm-repo && sudo apt-key add /var/visionworks-sfm-repo/GPGKEY
    sudo unzip visionworks-tracking-repo.zip -d /var/visionworks-tracking-repo && sudo apt-key add /var/visionworks-tracking-repo/GPGKEY
</p>
<p>
    <ol start="3">
        <li>Unzip the sources list to the apt path</li>
    </ol>

    sudo unzip -o sources.list.d.zip -d /etc/apt/sources.list.d/
</p>
<p>
    <ol start="4">
        <li>Reinstall the Firefox repository as the previous command overwrites the sources file</li>
    </ol>

    sudo add-apt-repository ppa:mozillateam/ppa
</p>
<p>
    <ol start="5">
        <li>Run the standard update and upgrade commands to ensure the links are being checked</li>
    </ol>

    sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
</p>
<p>
    <ol start="6">
        <li>Force install the Nvidia-l4t-init library</li>
    </ol>

    sudo dpkg -i --force-all /var/cache/apt/archives/nvidia-l4t-init_32.7.3-20221122092935_arm64.deb
</p>
<p>
    <ol start="7">
        <li>Install the most essential of the l4t libraries</li>
    </ol>

    sudo apt install nvidia-l4t-core nvidia-l4t-cuda nvidia-l4t-camera -y
</p>
<p>
    <ol start="8">
        <li>Move the cache files from previous versions and perform clean installs</li>
    </ol>

    sudo mv /var/lib/dpkg/info/ /var/lib/dpkg/backup/
    sudo mkdir /var/lib/dpkg/info/
    sudo apt update && sudo apt -f install
    sudo mv /var/lib/dpkg/info/* /var/lib/dpkg/backup/
    sudo rm -rf /var/lib/dpkg/info
    sudo mv /var/lib/dpkg/backup/ /var/lib/dpkg/info/
</p>
<p>
    <ul>
        Notes:
        <ul>
            <li>If any prompts appear on the screen, enter Y into the terminal</li>
            <li>Expect the install of nvidia-l4t-init, nvidia-l4t-initrd, nvidia-l4t-bootloader, and nvidia-l4t-xusb to fail</li>
        </ul>
    </ul>
</p>

</br>

<h3> Install the Required Packages </h3>
<p>
    <ol>
        <li>Open terminal emulator from the icon in the top left</li>
        <li>Run the following commands in order:</li>
    </ol>

    sudo apt install python3 python3-dev python3-pip python3-pil python3-smbus git git-lfs cmake ninja-build zip unzip gnome-shell-extension-manager -y
</p>
<p>

    git config --global user.name "2199 Jetson {Number}" && git config --global user.email "robolionsgit@gmail.com
</p>
<p>

    pip install -U pip setuptools wheel
</p>
<p>

    pip install transforms3d opencv-contrib-python pupil-apriltags
</p>
<p>

    pip install --find-links https://tortall.net/~robotpy/wheels/2023/raspbian/ wpilib robotpy-hal robotpy-halsim-gui robotpy-installer robotpy-wpilib-utilities robotpy-wpimath robotpy-wpinet robotpy-wpiutil robotpy robotpy-cscore
</p>
<p>
    <ul>
        Notes:
        <ul>
            <li>When prompted to chose a display manager, select gdm3</li>
            <li>The robotpy install can take a <strong>VERY</strong> long time to complete (up to four hours)</li>
            <li>For convenience, the robotpy install can be done with pip, but it will take even longer to complete</li>
        </ul>
    </ul>
</p>

</br>

<h3> Install VSCode: </h3>
<p>
    To install VSCode for for arm64, run the following commands:
</p>
<p>

    wget -O vscode.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-arm64"
</p>
<p>

    sudo apt install ./vscode.deb -y
</p>
<p>
    <ol>
        VSCode should now be available in the apps drawer and the Python extension can be easily installed from the extension menu.
    </ol>
</p>

</br>

<h3> Clone the Git Repositories: </h3>
<p>
    Run the following commands to clone the repositories:

    cd && cd Documents/
</p>
<p>

    git clone https://github.com/PIE-Cubed/2023-Jetson-Code && git clone https://github.com/PIE-Cubed/2023-Jetson-Code 2023-Jetson-Code-Test
</p>
<p>
    <ol>
        Once cloned, enter VSCode, navigate to the source control tab, click on the three dots in the top right, select the "checkout to..." option, and click on origin/testing to switch the 2023-Jetson-Code-Test folder to contain the development branch of the repository.
    </ol>
</p>

</br>
</br>

<h2> Finished! </h2>
<p>
    Congratulations! Your Jetson Nano should now be set up with a Xubuntu 22.04, Python 3.10.6, and all the required packages to run our custom April Tags detection.
</p>

</br>

<h3> Clean Up </h3>
<p>
    If you wish to free up disk space, the following commands will remove the unneeded archives:
</p>
<p>

    sudo rm -rf *.zip *.deb
</p>