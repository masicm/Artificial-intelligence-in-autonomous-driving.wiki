# IT-Girls - student project Artifficial Intelligence in Autonomous Driving 2022/23
## theme: Adaptive Cruise Control and Traffic Sign Recognition


First you should download and install Carla ([Carla installation](https://carla.readthedocs.io/en/latest/start_quickstart)). Then clone our repository. 

### Steps to start the program:
* Open Anaconda cmd
* Type: "conda activate myenv"
* Move to folder in which your Carla simulator is located with the help of the "cd" command
* Type: "CarlaUE4" to Anaconda cmd to start the simulator
* Move to Project root folder (with "cd" command)
* Type: python generate_traffic.py to Anaconda cmd (or python3 generate_traffic.py, depending on python version you have installed) to start traffic in the selected town map
* Move to the Direction folder, where our python script for the main node (master car) is located with the help of the "cd" command
* Type: python master_car.py (or python3 master_car.py) to run the script with the main node (master car with enabled ACC) and detect traffic signs and objects

You should now be able to drive the car through the city with the help of W/A/S/D keys on one (pygame) window and see detected vehicles and traffic signs on another (stream) and observe how the detection and ACC alghoritms work. 