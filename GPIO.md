On your UP there is a 2x40 header like Raspberry Pi one.  That pins are managed by this node.<br>
_Please refer [UP website](https://wiki.up-community.org) to learn more about your board._<br>

## 1. Node specifications
### Modes
This node supports two modes:
- ***Digital Output***, true/false output
- ***Digital Input***, true/false input
### Topics
- **Subscribed**:<br>
    `/upboard_ros/gpio/write` ([upboard_ros/ListGpio](https://github.com/gbr1/upboard_ros/wiki/msg:-ListGpio)), list of digital out commands
- **Published**:<br>
    `/upboard_ros/gpio/read` ([upboard_ros/ListGpio](https://github.com/gbr1/upboard_ros/wiki/msg:-ListGpio)), list of digital in readings
### Parameters
- `frequency` ([float](), _default: 100_), set in **Hz** reading updates
- `frame_id` ([String](), _default: "base_link"_), set frame_id
## 2. Setup
You can configure pins by copying and editing following lines in a .yaml file.
```
upboard_ros:
  DigitalOut: [<pin>,<pin>,...]
  DigitalIn: [<pin>,<pin>,...]
```
`<pin>` is a number from 1 to 40 according with your board pinout.<br>
You can find an example file used for tests in [config]() folder.

## 3. Run
You can run this node by typing:<br>
`rosrun upboard_ros gpio_node`<br>
## 4. Tests
### Check digital outputs
To turn **on pin 22**:<br>
`rostopic pub /upboard/gpio/write upboard_ros/ListGpio "{header: auto, gpio:[{pin: 22, value: 1}]}" --once`<br>
To turn **off pin 22**:<br>
`rostopic pub /upboard/gpio/write upboard_ros/ListGpio "{header: auto, gpio:[{pin: 22, value: 0}]}" --once`<br>
### Check digital inputs
`rostopic echo /upboard_ros/gpio/read`

### Sample launch
Reproduce following connections:<br>
![gpio schematic](https://user-images.githubusercontent.com/9216366/56963956-7bd07b00-6b5a-11e9-9035-89869120a68e.jpeg)
<br>
Then in terminal type:<br>
`roslaunch upboard_ros gpio_test.launch`<br><br>
Press button to change blink period.<br>
![https://www.youtube.com/watch?v=aepSXab6H2M](https://user-images.githubusercontent.com/9216366/56962507-06af7680-6b57-11e9-85b3-15c1774bee03.gif)<br>

## 5. Note
Used GPIO are set to 0 when gpio_node is killed.<br>
Max voltage for digital input is 3.3 volts.
