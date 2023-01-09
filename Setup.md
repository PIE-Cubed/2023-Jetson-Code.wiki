<h1>
    Setting up the Jetson Nano
</h1>
<p>
    Before setting up the Jetson, it is important to note that the Jetson Nano runs on a modified version of Ubuntu. As such, normal Ubuntu installation instructions cannot be used to set this system up.
</p>

</br>

<h2>
    Setup Materials
</h2>
<p>
    To set up the Jetson you will need:
    <ul>
        <li>A Computer</li>
        <li>A 32GB microSD card</li>
        <li>A microSD card to USB adapter</li>
        <li>A Micro-USB Power Supply capable of delivering 5 Volts @ 2 Amps</li>
        <li>A Keyboard and Mouse</li>
        <li>A Monitor</li>
    </ul>
</p>

</br>

<h2>
    Setup Procedure
</h2>
<p>
    Prior to Boot:
    <ol>
        <li>Download <a href="https://www.balena.io/etcher/">balenaEtcher</a> and follow the setup instructions</li>
        <li>Download the <a href="https://developer.nvidia.com/jetson-nano-sd-card-image">Jetson Nano Image</a></li>
        <li>Flash the image to the microSD card using balenaEtcher</li>
        <ul>
            <li>Note: This process will take about 10 minutes</li>
        </ul>
        <li>After the flash is complete, eject the microSD</li>
        <li>Insert the microSD card (with system image written to it) into the slot on the underside of the Jetson Nano module</li>
        <li>Connect the display, mouse, and keyboard to the Jetson</li>
        <li>Connect the Micro-USB power supply or DC power supply, which will power on the Jetson and boot it automatically</li>
        <li>A green LED next to the Micro-USB connector will light as soon as the Jetson powers on</li>
    </ol>
    After Boot:
    <ol>
        <li>Review and accept the Jetson EULA</li>
        <li>Select system language, keyboard layout, and time zone</li>
        <li>Create username, password, and computer name</li>
        <li>Select APP partition size (it is recommended to use the maximum size allowed)</li>
    </ol>
</p>

</br>

<h2>
    Finish:
</h2>
<p>
    Congratulations! Your Jetson Nano should now be set up to run all April Tags detection.
</p>