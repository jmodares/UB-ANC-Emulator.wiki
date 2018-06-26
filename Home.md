Welcome to the University at Buffalo's Airborne Networking and Communications (UB-ANC) Ecosystem wiki! UB-ANC is an open software/hardware platform that aims to facilitate simulation-based and experimental drone networking research. The goal of this wiki is to introduce you to the UB-ANC Ecosystem and provide tutorials so that you can use it for your own research on drone networking and multi-agent control. 

# Why UB-ANC?

Miniaturization of hardware, sensing, and battery technologies have enabled cheap, practical design of micro air vehicles (MAVs) for civilian and hobby applications. In parallel, several applications are being envisioned that bring together networks of MAVs to accomplish large tasks by coordinating with each other. Despite these advancements, and (FAA rules)[https://www.faa.gov/uas/] governing their use, it is still very challenging to experiment with multiple networked MAVs. To address this problem, we developed an open software/hardware platform called the University at Buffalo's Airborne Networking and Communications (UB-ANC) Ecosystem. 

# The UB-ANC Ecosystem
In this wiki, we will focus on two of the main components of the UB-ANC Ecosystem: 

*item **UB-ANC Agent**: The [UB-ANC Agent](https://github.com/jmodares/UB-ANC-Agent) software specifies the mission behavior and can be directly executed on a [MAVLink](https://mavlink.io/en/) compatible drone.

*item **UB-ANC Emulator**: The [UB-ANC Emulator](https://github.com/jmodares/UB-ANC-Emulator) provides an environment to design, implement, and test various missions involving one or more drones in software, and greatly simplifies transition to experimentation. We have integrated the network simulator [ns-3](https://www.nsnam.org/) into the UB-ANC Emulator to enable high-fidelity network simulation.

# Compatibility
For example, we have deployed the UB-ANC Agent software on our own custom-built drone using a Pixhawk 2.1 flight contorller single-board computer (Raspberry Pi 2, Raspberry Pi 3, or ODROID XU4) connected to a Pixhawk or Pixhawk 2 flight controller



