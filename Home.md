# Speedier lookups with rosbag info -y --key

Project was based on issue reported here <https://github.com/ros/ros_comm/issues/944>


The tool is working slowly due to frequent calls on hard drive. This conclusion was made according to results of several tests using linux *time* command which reported that real time was much greater than user and sys time taken together. So the main goal was to minimize a number of hd calls.

As the issue reports problems only with running tool with specified key, an obvious solution was only to fetch the information required for this key and do not read the file completely. Although it gave more than satisfactory results on keys *path*, *size*, *version*, *topics* and so on speeding it up almost by hundred times, it still takes a long time to run it with key *compression* as it requires reading *Chunk Headers*.

The original tool was implemented in python <https://github.com/ros/ros_comm/tree/lunar-devel/tools/rosbag/src/rosbag>, my implementation is based on existing code for parsing bag files <https://github.com/ros/ros_comm/blob/lunar-devel/tools/rosbag_storage/src/bag.cpp> to reduce number of possible mistakes.

To build this project you need to create catkin_ws, following this instruction <http://wiki.ros.org/catkin/Tutorials/create_a_workspace>,  clone or download this repository and call cmake and make. The executable file will be put on directory *devel/lib/rosbag-info*. Note that you may run it **only** with option *-y* and with specified key.

The project is not finished yet. The main incompleteness is that it does not provide any information about frequency. It will be done in the nearest future. Also no optimizations were made for version 1.02 which is outdated (the current version is 2.00). There are some other less noticeable flaws which must be improved.

I cannot guarantee that this code works correctly (see previous paragraph) but I suppose that it does on most files, unless I missed something. I tested it on files downloaded from here <http://projects.csail.mit.edu/stata/downloads.php>. Run both the original *rosbag info* tool and this code on chosen file and compare results. It may be easier to redirect output to files and use *diff* command to compare them. To install the original tool follow this link <http://wiki.ros.org/ROS/Installation>.



   

