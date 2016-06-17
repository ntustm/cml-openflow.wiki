# openflow-cml
##   1. Introduction
The OpenFlow Swtich contains hardware datapath implemented on NetFPGA-CML,and software client implemented on PC. NetFPGA-CML is plugged into PC with PCI-e interface. Hardware datapath matains Flow Table to make forwarding decision, as well as Flow Table can be modified by controller through OpenFlow Protocol. OpenFlow agent is responsible to translate OpenFlow 
message packets to specific operations on hardware.
##   2. Enviroment Set-up
###       2.1 Device
###       2.2 OS/Tools
OS:     Fedora 20/Kernel
Env:    Xilinx 14.6, gcc
Tools:  git, wireshark-gnome, iperf, python
Fedora use
          echo y|yum install gcc git
git clone https://github.com/ntustm/cml-openflow.git

##   3. Build Project
###       3.1 Hardware Part
###       3.2 Software Part
###       3.3 Controller
##   4. Running
##   5. Contact
##   Appx.I  File Tree
##   Appx.II  
openflow-cml<br>
|<br>
+------ hw<br>
|<br>
+------ lib/hw<br>
|        |<br>
|        +---- std (modules from NetFPGA-CML base code)<br>
|        |<br>
|        +---- contrib (modules from ours and third-party)<br>
|<br>
+------ nf1_cml (script executing download to board)<br>
|<br>
+------ bitfiles (temporary stored ready-to-download bitfiles)<br>
|<br>
+------ sw (contains pcie driver)<br>
|<br>
+------ Makefile (make hw/download)<br><br>