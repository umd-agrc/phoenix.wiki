```
cd ~/catkin_ws/src
git clone -b rotocopter https://github.com/umd-agrc/phoenix.git
mv -T phoenix rotocrawler
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
```