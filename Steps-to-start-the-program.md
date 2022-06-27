First you should download and install Carla ([Carla installation](https://carla.readthedocs.io/en/latest/start_quickstart)). Then clone our repository. 

### Steps to start the program:
* Open Anaconda cmd
* Type: "conda create -n myenv python=3.8"
* Type: "pip install Carla"
* Type: "conda activate myenv"
* Move to folder in which your Carla simulator is located with the help of the "cd" command
* Type: "CarlaUE4" to Anaconda cmd to start the simulator (simulator acts as server)
* Move to Project root folder (with "cd" command)
* Type: python generate_traffic.py (acts as client) to Anaconda cmd (or python3 generate_traffic.py, depending on python version you have installed) to start traffic in the selected town map 
* Open new Anaconda cmd for another Carla client 
* Type: "conda activate myenv"
* Move to the Direction folder, where our python script for the main node ("master car", acts as Carla client) is located with the help of the "cd" command
* Type: python master_car.py (or python3 master_car.py) to run the script with the main node (master car with enabled ACC) and detect traffic signs and objects

You should now be able to drive the car through the city with the help of W/A/S/D keys on one (pygame) window and see detected vehicles and traffic signs on another (stream) and observe how the detection and ACC alghoritms work. 

![image](https://user-images.githubusercontent.com/77195829/175996498-503e2c20-38b8-484c-9a4d-1d14b6e25f62.png)



