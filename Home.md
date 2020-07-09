Welcome to the University at Buffalo's Airborne Networking and Communications (UB-ANC) Ecosystem wiki! UB-ANC is an open software/hardware platform that aims to facilitate simulation-based and experimental drone networking research. The goal of this wiki is to introduce you to the UB-ANC Ecosystem and provide tutorials so that you can use it for your own research on drone networking and multi-agent control.

**Click [here](#quick-start-guide) to skip to the _quick start guide_, or keep reading for more information.** 

**Click [here](https://journals.sagepub.com/doi/10.1177/1756829319837668) to read our paper in the 
International Journal of Micro Air Vehicles about the UB-ANC Emulator. If you use the UB-ANC Emulator in your research, please cite it as follows:**

J. Modares, N. Mastronarde, and K. Dantu, "Simulating unmanned aerial vehicle swarms with the UB-ANC Emulator," International Journal of Micro Air Vehicles, vol. 11, April 2019.

# Why UB-ANC?
Miniaturization of hardware, sensing, and battery technologies has enabled cheap, practical design of drones for civilian and hobby applications. In parallel, several applications are being envisioned that bring together networks of drones to accomplish large tasks by coordinating with each other. Despite these advancements, and [FAA rules](https://www.faa.gov/uas/) governing their use, it is still very challenging to experiment with multiple networked drones. To address this problem, we have developed an open software/hardware platform called the University at Buffalo's Airborne Networking and Communications (UB-ANC) Ecosystem.

**We believe that this platform can bring together robotics, multi-agent control, and networking researchers to make breakthroughs in *network-resilient* command and control, path planning, and task allocation.**


# The UB-ANC Ecosystem
In this wiki, we will focus on two of the main components of the UB-ANC Ecosystem: the **UB-ANC Agent** and the **UB-ANC Emulator**.

## UB-ANC Agent
The [UB-ANC Agent](https://github.com/jmodares/UB-ANC-Agent) software specifies the drone's behavior and can be directly executed on [compatible drone platforms](#compatible-drone-platforms).

## UB-ANC Emulator
The [UB-ANC Emulator](https://github.com/jmodares/UB-ANC-Emulator) provides an environment to design, implement, and test various missions involving one or more drones in software, and greatly simplifies transition to experimentation. We have integrated the network simulator [ns-3](https://www.nsnam.org/) into the UB-ANC Emulator to enable high-fidelity network simulation.


# Compatible drone platforms
The UB-ANC Agent software is designed to run on [MAVLink](https://mavlink.io/en/) compatible drones. We have successfully tested it on a variety of drones as summarized below.

## Custom-built drones
We have deployed the UB-ANC Agent software on our own custom-built drones using various combinations of flight controllers (running [ArduCopter](http://ardupilot.org/copter/) firmware) and single-board computers (hosting the [UB-ANC Agent](https://github.com/jmodares/UB-ANC-Agent) software). For instance, we have had success using the following options:

* **Single-board computers:** Raspberry Pi 2, Raspberry Pi 3 and ODROID XU4
* **OS:** 64-bit Ubuntu 16.04 LTS hosted on the single-board computer
* **Flight controllers:** APM 2.6, Pixhawk, and Pixhawk 2.1
 
On our custom drones, the single-board computer is connected to the flight controller via USB.

## Commercial off-the-shelf drones
We have deployed the UB-ANC Agent software on the [Intel Aero Ready to Fly Drone](https://click.intel.com/intel-aero-ready-to-fly-drone.html) running 64-bit Ubuntu 16.04 LTS.


# Quick start guide
The quickest way to get started is to download our 64-bit Ubuntu 16.04 LTS virtual machine (VM), which we provide in Open Virtual Appliance (OVA) format.

0. Download your preferred virtualization software. Some recommendations can be found [here](https://github.com/jmodares/UB-ANC-Emulator/wiki/Virtual-Machine-Setup).
1. Download the UB-ANC Emulator VM [here](https://buffalo.box.com/s/zjfmsa5pnefxqbuurbuo15308bmhj8t3) and import it into your chosen virtualization software. **The password to log in to the VM is `UB_ANC`.** This VM comes with the UB-ANC Emulator already built for you in **~/ub-anc/emulator**.
2. Run the default follower mission in the emulator (following [these](https://github.com/jmodares/follower) instructions).
3. Build and run the [UB-ANC Agent](https://github.com/jmodares/UB-ANC-Agent) template mission in the emulator.

If you prefer to set everything up yourself, follow these steps:

0. If you do not already have Linux on your machine, we recommend following [these](https://github.com/jmodares/UB-ANC-Emulator/wiki/Virtual-Machine-Setup) instructions to set up a 64-bit Ubuntu 16.04 LTS virtual machine.
1. Set up the [UB-ANC Emulator](https://github.com/jmodares/UB-ANC-Emulator) on your system. 
2. Follow steps 2 and 3 described above.


# Documentation overview 
In the coming months we will provide tutorials covering the UB-ANC Agent software, designing missions involving multiple networked drones (quadrotors and fixed-wing), and deploying the software on different drone platforms.
 
To be completed...

> All product and company names are trademarks or registered trademarks of their respective holders. Use of them does not imply any affiliation with or endorsement by them.
