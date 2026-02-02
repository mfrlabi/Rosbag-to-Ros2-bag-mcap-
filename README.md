# Rosbag-to-Ros2-bag-mcap-


Miscellaneous


1. Converting ros1 data to ros2 Install pip install -i https://pypi.tuna.tsinghua.edu.cn/simplerosbags


Convert:

      rosbags-convert --src [your_Ros1 bag_file.bag]--dst [output Ros2 bag directory]

      (myenv) labi@lb:~$ rosbags-convert --src "/home/labi/open source data/2020-03-14-16-45-35.bag" --dst "/home/labi/ros2_bag"
