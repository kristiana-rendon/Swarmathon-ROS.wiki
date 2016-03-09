# Setting up Manual Mode
### Gist from swarmathon guide book
1. SSH into the rover. Consult the connecting to rover wiki
2. Edit the .bashrc with editor of your choice. command: "vim /home/swarmie/.bashrc"
3. go the the last 11 line of the code. "page down button"
4. Put a # in front of the line to comment out in bash
5. comment out the last 11 line of the code with pound tags. 

# Running code in manual mode
### In manual mode, robot does not run ROS on boot. 
1. SSH into the rover. 
2. change directory to rover_workspace. command "cd /home/swarmie/rover_workspace/"
3. run roscore. command "nohup roscore &"
4. Open a second terminal and login to the rover. Or use screen or tmux.
5. change directory to misc. command "cd /home/swarmie/misc/"
6. run rover_onboard_node_launch.sh. command "./rover_onboard_node_launch.sh localhost"
7. flip the motor controller switch to up position if not on. 