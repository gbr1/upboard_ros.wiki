On UP board and UP2 there are some **leds**.<br>
You have 3 leds for UP board (_green, yellow, red_) and 4 for UP2 (_blue, yellow, green, red_).<br>
_Please refer [UP website](https://wiki.up-community.org)_ to learn more about your board.<br>
In the image you can find leds mounted on UP Squared.<br>

---
insert image
---

## 1. Node specifications
### Topics:
- **Subcribed:**<br>
    `/upboard_ros/leds` ([upboard_ros/Leds]()), list of leds commands

## 2. Run
You can run this node by typing:<br>
`rosrun upboard_ros led_node`<br>

## 3. Tests
### Easy test
To launch a test sequence for your leds just use:<br>
`roslaunch upboard_ros led_test.launch`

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