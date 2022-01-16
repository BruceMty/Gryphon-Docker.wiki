Welcome to the Gryphon-Docker wiki!

The Gryphon GUI may be run from a Ubuntu-based Docker image using X-11 or VNC:

* **X-11**: This works by redirecting the X Window System through Docker to the host X Window system.  This works on Linux.  Not tested on Mac.

    Build the Docker image and then run it as follows:

        cd Gryphon-Docker/ubuntu_x11
        ./build_gryphon.bash
        ./run_gryphon.bash

* **VNC**: This works by running Gryphon as a VNC Server, then running a VNC Client and connecting to the Server.  The connection uses the VNC TCP protocol on port 5900.  This should work on any X86 system (Win, Linux, X86-based Mac) that supports Docker and VNC.  Only tested on Linux.

    Build the Docker image and then start Gryphon as a VNC Server service:

        cd Gryphon-Docker/ubuntu_vnc
        ./build_gryphon.bash
        ./run_gryphon.bash

    Then in a separate terminal start the VNC Client:

    * Start a VNC client.  Several open-source VNC clients are available.  For example on Ubuntu 21 type "remmina":

            remmina

    * In the Remmina Remote Desktop GUI select the `VNC` protocol, and, for port, enter `localhost:5900`.
