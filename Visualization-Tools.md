### Visualization Tools

This project includes some visualization tools for monitoring data while running the simulation using **RQT** and **RViz**.  The related layout files are stored in the **/ros/src/visualization/** folder.

#### RQT (multipurpose dashboard)
* **Setup:**
    For plotting data in RQT, the [rqt_multiplot_plugin](https://github.com/ethz-asl/rqt_multiplot_plugin) is used instead of the base [rqt_plot](https://github.com/ros-visualization/rqt_plot) for better plotting features and performance.  To install the multiplot plugin, run:

    ```
    sudo apt-get update
    sudo apt-get install ros-kinetic-rqt-multiplot
    rqt --force-discover
    ```

    If successful, the multiplot plugin should be available in the RQT menu *Plugins > Visualization > Multiplot*.

    After installing the multiplot plugin, a basic RQT layout can be imported by going to the RQT menu *Perspectives > Import* and select the **rqt_basic.perspective** file.

* **Operation:**
    To use RQT to monitor data, after roslaunching the styx program and connecting to the simulator, start another shell in the /ros/ folder and run:

    ```
    source devel/setup.bash
    rqt
    ```

    Switch to the Basic perspective if not already loaded by default, and confirm communication by enabling one of the topics in the Topic Monitor.
    To start the plots, click the **play all** button at the top right of the multiplot pane.

    [<img src="https://github.com/team-fusionx/CarND-Capstone/blob/master/imgs/screen_rqt_basic.png" width="800">](https://github.com/team-fusionx/CarND-Capstone/blob/master/imgs/screen_rqt_basic.png)

#### RViz (3D scene view)

* **Setup:**
    To visualize the car's position relative to the waypoints and traffic lights in an RViz 3D scene, a **visualization node** is used to publish a **/visualization_marker_array** topic to populate the objects.

    The visualization node publishes when the parameter *vis_enabled == True*, set by default in the **styx.launch** file.  When using **site.launch** in the actual vehicle, the visualization node is not launched to reduce bandwidth.

    RViz is included in the ROS desktop install, so no additional setup is needed.

* **Operation:**
    RViz can be run either as a stand-alone program or as a plug-in within RQT.  To use it as a stand-alone program, after roslaunching the styx program and connecting to the simulator, start another shell in the /ros/ folder and run:

    ```
    source devel/setup.bash
    rviz
    ```

    A basic RViz layout can by loaded by going to the RViz menu *File > Open Config* and select the **rviz_basic.rviz** file.

    To use it as an RQT plug-in, after roslaunching the styx program and connecting to the simulator, start RQT and import/switch to the Basic Rviz perspective (**rqt_basic_rviz.perspective** file).  Confirm communication by enabling the **/visualization_marker_array** topic in the Topic Monitor and checking for markers in the array.

    In the RViz panel, the view can be switched between saved view settings in the *Views* list on the right side.  The mouse wheel and left/middle buttons can be used to move/zoom the camera.

    [<img src="https://github.com/team-fusionx/CarND-Capstone/blob/master/imgs/screen_rviz_basic" width="800">](https://github.com/team-fusionx/CarND-Capstone/blob/master/imgs/screen_rviz_basic)