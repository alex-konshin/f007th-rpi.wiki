Configuration file may contains configuration commands and long form of almost any [command line option](Command-line-arguments).
You can also specify option **config** with path to another configuration file that will be included.

Symbol '#' starts a comment at any position of any line.
```
gpio 27
celsius # Temperature will be shown in degrees on the Celcius scale.

# The max time in minutes when the utility does not send new data to server if the value is not changed.
max-gap 5
```

Any command or option must start at the first position of the line. If a line starts with blanks or tabs then it is a continuation of the previous command.
```
# Example of a single configuration command
action_rule id=test2 sensor="Alex office"
  metric=F bounds=72.5..73.5[10:00]73..74[17:00]72..75[8:00]
  cmd_hi="echo \"test2 cmd_hi %F\""
  cmd_lo="echo \"test2 cmd_lo %F\""
``` 

#### Configuration file commands:
##### sensor
```
sensor <type> [<channel>] <rolling_code> <name>
```
Defines a sensor and gives a name to it. This name is printed or sent to server with sensor's data. An argument `<name>` can be any word without blanks or quoted string.
Argument `<type>` could be one of (case insensitive): `f007th`, `f007tp`, `00592txr`, `hg02832`, `tx6`, `wh2`, `ft007th`.
Argument `<rolling_code>` may be decimal number or hex number started with `0x`. 
Warning: Argument `<channel>` is not optional: You must specify it if this particular sensor type has channels. For sensors of type 00592txr the value of channel is A, B or C. For sensors f007th and f007tp it should be a number 1..8. For sensor hg02832 it should be number 1..3.

##### action_rule
```
action_rule id=<rule_id> sensor=<sensor_name> metric={F|C|H|B} [cmd_lo=<system_command>] [cmd_in=<system_command>] [cmd_hi=<system_command>] bounds=<schedule_with_ranges>
```
Defines the action to be executed when the current value (defined by metric) passes specified borders (defined by bounds).
  

  
#### Example of configuration file without MQTT:
```
# Commands/options MUST start at the first position of the line.
# If line starts with blanks then it continue the definition from the previous line.
# Any comments are started with hash. Empty lines are ignored.

gpio 27
#all-changes
#verbose
httpd 8888

server-type InfluxDB
send-to http://m700.dom:8086/write?db=smarthome
max-gap 5

log-file "f007th-send.log"

sensor f007th   1  13 "Server room"
sensor f007th   2  19 "Main bedroom"
sensor f007th   4 120 "Alex office"
sensor f007th   5 174 "Kitchen"
sensor f007th   6  48 "TV room"
sensor f007th   7  88 "Garage"

sensor f007th   1  191 "Neighbor 2"
sensor 00592txr A 0x5c "Neighbor 1"
sensor 00592txr A  146 "Backyard"

sensor tx6  104 "LaCrosse TX7U 1" # note that channel is missing
sensor tx6   92 "LaCrosse TX7U 2"

action_rule id=test1 sensor="Auriol" metric=F cmd_hi="echo \"test1 cmd_hi %F\"" cmd_lo="echo \"test1 cmd_lo %F\"" bounds=72.5..73.5[10:00]73..74[17:00]72..75[8:00]

# multiline definition: lines started with blanks continues definition of command
action_rule id=test2 sensor="Auriol"
  metric=F bounds=72.5..73.5[10:00]73..74[17:00]72..75[8:00]
  cmd_hi="echo \"test2 cmd_hi %F\""
  cmd_lo="echo \"test2 cmd_lo %F\""

``` 

#### Example of configuration file with MQTT:
```
# Commands/options MUST start at the first position of the line.
# If line starts with blanks then it continue the definition from the previous line.
# Any comments are started with hash. Empty lines are ignored.

gpio 27
#all-changes
#verbose
httpd 8888

server-type InfluxDB
send-to http://m700.dom:8086/write?db=smarthome
max-gap 5

log-file "f007th-send.log"

sensor f007th   1  13 "Server room"
sensor f007th   2  19 "Main bedroom"
sensor f007th   3  85 "Roman room"
sensor f007th   4 120 "Alex office"
sensor f007th   5 174 "Kitchen"
sensor f007th   6  48 "TV room"
sensor f007th   7  88 "Garage"
sensor f007th   8  83 "Dirty room"

sensor f007th   1 191 "Neighbor 2"
sensor 00592txr A  92 "Neighbor 1"
sensor 00592txr A 146 "Backyard"

sensor tx6        104 "LaCrosse TX7U 1"
sensor tx6         92 "LaCrosse TX7U 2"

# MQTT broker connection information
mqtt_broker host=m700.dom port=1883 client_id=RPi4 user=pi password=censored

# A rule that always sends temperature in Fahrenheit to broker
mqtt_rule id=alex_office      sensor="Alex office" metric=F topic=sensors/temperature/alex_office msg=%F

# Rules that potentially may controls HVAC unit
mqtt_bounds_rule id=cool sensor="Alex office" metric=F topic=hvac/cooling msg_hi=on msg_lo=off bounds=72..77[24:00]70..77[8:00]
mqtt_bounds_rule id=heat sensor="Kitchen" metric=F topic=hvac/heating msg_hi=off msg_lo=on bounds=72..77[24:00]70..77[8:00]
``` 

