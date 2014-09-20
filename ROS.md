# What the hell is ROS?

[ROS](http://en.wikipedia.org/wiki/Robot_Operating_System) stands for Robot Operating System. It is a set of tools and libraries (frameworks) to help create robotic systems. At the very basic level, ROS allows you to create nodes (different modules of your robot) that communicate with each other in a very modular way (and gives you tools to monitor the communication).

# Why ROS?
* Learning from our past mistakes (avoid reinventing the wheel).
* Utilize all the tools (for monitoring and debugging).
* Use already-existing libraries instead of creating them from scratch.
* Fastest way to get a robot up and running. 

# Tutorials

Here are instructions for beginners:

* Install [Ubuntu 12.04](http://howtoubuntu.org/how-to-install-ubuntu-12-04-precise-pangolin) on your laptop (you may use a virtual machine if you really want to). Get familiar with using the Bash terminal (a quick search for Bash tutorial brings up [this](http://cli.learncodethehardway.org/book/)). I recommend you go over this if you're not comfortable with using the terminal.
* Install ROS Hydro (not Indigo for now) by following instructions [here](http://wiki.ros.org/hydro/Installation/Ubuntu).
* Go over [these tutorials](http://wiki.ros.org/ROS/Tutorials) in this order: #1, #2, #3, #4, #5, #7, #9, #11, #13, #15, #16, and then the rest. 

# How to set up a ROS system

What you need to do:

* Install any ROS distro you want (hydro preferred).
* Clone the [repo](https://github.com/chicagoedt/Software_IGVC) on your machine (to get a local copy).
* Source the setup.bash file for your particular ROS installation (usually in /opt/ros/<ros-distro-you-want-to-use>/setup.sh).
* Now you can go into the catkin workspace folder of your repo (usually catkin_ws), then run catkin_make to build the packages (will be stored in build and devel folders).
* Source the the setup.sh file in your devel folder in order to access the packages in the repo (assuming you built them by running catkin_make).
* Now you can run your packages and do stuff to them. 

Note: You can paste the source commands into your ~/.bashrc file if you want to avoid typing in the source commands in every terminal you ever open...

Another note: if you decide to switch to another ROS distro, then just source its setup.bash instead of the old one. Now delete your old devel and build folders and then run catkin_make again. Run the following command to check whether your system has actually switched distros (read the name of the distro in the response): `export | grep ROS`

Yet another note: when creating new packages, make sure to include the package.xml and CMakeLists.txt files. Check out this article for Using CMake.

# C++ and Python

With ROS, you can write nodes in either C++ or Python (and they automatically work together). Since most of our code relies on C++ libraries (such as SerialPort), most of our nodes will be written in C++. Read this [article](http://wiki.chicagoedt.org/wiki/C%2B%2B_Tips) for C++ Tips. Some nodes may be written in Python (if possible and if they make life easier).

# Useful ROS Tricks

* When running a ROS node using `rosrun`, you can remap arguments or assign parameters as shown [here](http://wiki.ros.org/Nodes).
* Make sure your package is set up right, and that your message files are being generated properly (very common kind of build error). 

# Notes & Hints (useful things we learned along the way)

* The documentation might seem to be a bit shotty and sparse sometimes. That's ok, try the QA website or ask more experienced members.
* Remember, there's a few books out there for ROS; make sure you read them whenever you get bogged down on a problem!
* Give yourself a pat on the back; this is pretty hardcore stuff, so it's normal to feel frustrated and challenged.
* Most importantly, plan and design your code WAAAY before you actually START writing the code. First, make a sketch with pencil and paper. Then, try to fill it in with higher-level pseudo-code. Afterwards, write a comment block for each function (with proper documentation standards) explaining (in plain English) what it takes as parameters, what it does, and what it returns. 95% of the bug-catching and head-scratching will be done by now (automatically). Finally, fill in your beautiful comment blocks with actual code and run tests. 

# Coding Style

Consistency is the top priority. It doesn't matter what you think is better, what matters most is that the entire team uses a consistent style. Therefore, we should all conform to the official ROS standards here (for C++). For Python, just refer to this PEP8 link.

Here's a summary (or cheat-sheet) that you should use (it's not comprehensive but should be a helpful pointer):
## Naming

    The following should be under_scored: packages, topics, files, libraries, and variables (including function arguments).
* Constants should be ALL_CAPITALS.
* Classes should be CamelCased, while functions should be camelCased. (note the first character case)
* Global variable name example: g_my_var (note g_ at beginning)
* Member variable name example: my_var_ (note trailing underscore) 

## Licenses

Please include a license statement at the beginning of every source code file. Check out the already-existing files in the repo for an example (just copy and paste them over). We use the GNU GPL license. Check out this article for Correctly Licensing.

## Formatting

* Indent each block using 2 spaces (don't use tab character).
* Braces go on their own lines.
* Use unsigned int instead of uint for portability. 

# Books

* [A Gentle Introduction to ROS](http://www.cse.sc.edu/~jokane/agitr/)
* [Learning ROS for Robotics Programming](http://www.packtpub.com/learning-ros-for-robotics-programming/book) (hard-copy available in shop). 

# List of Readings
* [ROS Powerpoints](http://u.cs.biu.ac.il/~yehoshr1/89-685/)
* [ROS Where Next?](http://wiki.ros.org/ROS/Tutorials/WhereNext)
* [Tutorials for Navigation stack in ROS (has literally all tutorials for navigation in ROS)](http://wiki.ros.org/navigation/Tutorials)
* [Dr. Hessmer's Navigation Tutorial](http://www.hessmer.org/blog/2011/04/24/using-the-ros-navigation-stack/)
* [EKF ROS](http://wiki.ros.org/robot_pose_ekf) (does extended Kalman Filter for robot position input. There's tons of more stuff like that in ROS Navigation stack)
* [TF Tutorials in ROS](http://wiki.ros.org/tf/Tutorials)
* [PID Controller Wikipedia](http://en.wikipedia.org/wiki/PID_controller)
* [List of ROS APIs](http://wiki.ros.org/APIs)
* [Gazebo Tutorials](http://gazebosim.org/wiki/Tutorials)
* [Courses taught using ROS](http://wiki.ros.org/Courses)
* [ROS Start Guide (has Concepts pages)](http://wiki.ros.org/ROS/StartGuide)
* [ROS Tools page](http://wiki.ros.org/Tools)
* [Kalman Filter StackExchange](http://robotics.stackexchange.com/questions/277/why-do-i-need-a-kalman-filter)
* [ROS Cheat Sheet](http://u.cs.biu.ac.il/~veredm/89-689/ROScheatsheet.pdf)
* [5-day Course on ROS](http://fei.edu.br/~murilo/rosfei/ROS_Intro_Day1_handout.pdf) 