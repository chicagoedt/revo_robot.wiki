Here will be shown how to create simple unit test using the gTest framework and ROS.

# Intro to Testing
To start off, read [this post](http://www.jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/) to get an idea of what testing is and why you need tests. Pretend it's C++, not Python... :)

Then, look at how [ROS does testing](http://wiki.ros.org/UnitTesting).

# rospy testing
ROS + Python use the module called [unittest](http://wiki.ros.org/unittest) for testing.

# roscpp testing
ROS + C++ use the module called [gtest](http://wiki.ros.org/gtest) for testing.

# Jenkins server for Continuous Integration
We will need to set up some sort of server that continuously tests each piece of code that is added. We will most likely use [Jenkins](http://jenkins-ci.org/). We're currently setting one up for EDT. Stay tuned...