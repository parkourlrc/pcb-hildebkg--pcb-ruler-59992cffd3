# PCB Ruler

This project was designed in KiCad 9.0.6.

![PCB ruler front side](pcb-front.png)

![PCB ruler back side](pcb-back.png)

All footprints used are contained within the [\PCB-ruler.pretty](/PCB-ruler.pretty/) folder. I made many of these in other programs and then utilized KiCad's Image Converter tool to generate footprints from screenshots [here](/footprint-source/image-files.zip). Hand-drawn images were created in GIMP. Table-based footprints were created using LibreOffice Calc [here](/footprint-source/charts.ods). The logic gate/circuit-related footprints were created using KiCad's Symbol Editor and Schematic Editor tools.

To change the PCB color **in KiCad**, go to File > Board Setup > Board Stackup > Physical Stackup and change the front/back mask colors as desired. To see this update in the 3D Viewer, make sure the "Use board stackup colors" box is checked in the Appearance Manager.

Fabrication files are located in [/gerbers](/gerbers/). Use an ENIG surface finish for better visual results.
