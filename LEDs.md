On UP board and UP2 there are some **leds**.<br>
You have 3 leds for UP board (_green, yellow, red_) and 4 for UP2 (_blue, yellow, green, red_).<br>
_Please refer [UP website](https://wiki.up-community.org) to learn more about your board._<br>

## 1. Node specifications
### Topics:
- **Subcribed:**<br>
    `/upboard_ros/leds` ([upboard_ros/Leds](https://github.com/gbr1/upboard_ros/wiki/msg:-Leds)), list of leds commands

## 2. Run
You can run this node by typing:<br>
`rosrun upboard_ros led_node`<br>

## 3. Tests
### Easy test
To launch a test sequence for your leds just use:<br>
`roslaunch upboard_ros led_test.launch`<br>
<br>
You will see a sequence:<br>
![https://www.youtube.com/watch?v=SyPCCiDiLIw](https://user-images.githubusercontent.com/9216366/56963016-390da380-6b58-11e9-99fb-32cefb355f6b.gif)<br><br>


### Manual test:
1. Open a terminal:<br>
`roscore`
2. In a new terminal:<br>
`rosrun upboard_ros led_node`<br>
3. In a new terminal:<br>
to turn on blue led:<br>
`rostopic pub /upboard/leds upboard_ros/Leds "{header: auto, leds:[{led: 1, value: 1}]}" --once `<br>
to turn off blue led:<br>
`rostopic pub /upboard/leds upboard_ros/Leds "{header: auto, leds:[{led: 1, value: 0}]}" --once `<br>
## 4. Notes
When led_node is killed all leds are turned off.<br><br>