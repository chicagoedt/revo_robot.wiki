![Chicago EDT's IGVC robot Scipio](https://s3-us-west-2.amazonaws.com/chicagoedt/Scipio_Full_Assembly.png)

# How to Use Scipio
ROS
* Install ROS [Hydro](http://wiki.ros.org/hydro/Installation). We are currently porting over to Indigo, only thing that is keeping us from being completely on Indigo is some Gazebo ROS plugins. Should be 100% ported by November.

Using Scipio Code
* Go to wherever your catkin workspace is
    * Example: My catkin workspace is located in `~/edt/scipio_ws/`(You don't have to specifically name it         "catkin_ws". I will be calling it "scipio_ws".
         * So i type `cd ~/edt/scipio_ws/src`
* Go to github and **Fork the [Repo]**(https://github.com/chicagoedt/Software_IGVC/).
* `git clone **YOUR FORKED REPO**` <-- Make sure that is in your catkin_ws/src/ folder
* `cd ..` So now you should be in `edt/scipio_ws/`
* Type `catkin_make` to compile all of the code
* Make some changes (_refer to the "Development Workflow" section below_)
* Recompile your changes (`catkin_make` in the scipio_ws/ folder)
* commit changes (_refer to the "Development Workflow" section below_)
* push to **YOUR** forked repository (_refer to the "Development Workflow" section below to know which branch you should push to at what point in time_)

Running Scipio
* ??

Testing Scipio
* ??