On day I watched a tutorial on basics of LTSpice and how to create custom model of LED.
Below are the steps I lerned to add custom model of LED.


YT video: https://youtu.be/7jiKULI0iB4?si=N0RQwLPiV9UWrg0n

## First Ever Circuit in LTSpice

<p align="center">
  <img src="screenshots/1_first_ltspice.png" width="600">
</p>

To make circuit just get components from library and connect with wire tool.
To show voltages and current across lines Left click on connection lines.


## Model of LED that its Parameters: 
in the blue highlighted text is given the LED Model parameters and what they represent.

<p align="center">
  <img src="screenshots/2_LED_param.png" width="600">
</p>

## Renaming & custom LED .model

Keep only the important parameters which doesn't have large effect if removed
<p align="center">
  <img src="screenshots/3_imp_param_only.png" width="600">
</p>


Right click on LED and Rename it 
<p align="center">
  <img src="screenshots/3_1_Rename.png" width="600">
</p>


Right click on LED model and Rename it 
<p align="center">
  <img src="screenshots/3_2_Rename.png" width="600">
</p>


## Saving custom renamed model 
Locate the below file in your windows files
<p align="center">
  <img src="screenshots/4_locate_file.png" width="600">
</p>

Open the file and paste your model in the file
<p align="center">
  <img src="screenshots/5_paste_model.png" width="600">
</p>

After pasting save the file and restart LTSpice
<p align="center">
  <img src="screenshots/6_Restart.png" width="600">
</p>
After restarting you will see your newly componet at the start op library under Type LED

## Transient Simulation
In transient simualtion you can monitor the voltage or current through the connections or componets in the form of waveform/graph
<p align="center">
  <img src="screenshots/7_transient_sim.png" width="600">
</p>
