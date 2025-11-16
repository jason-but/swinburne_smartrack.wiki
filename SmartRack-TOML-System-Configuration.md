All library classes and package applications will draw from a configuration file which manages the SmartRack system configuration. This file is loaded by the `Configuration` singleton class the first time it is called, contents of the file are accessed via properties of `Configuration()`.

This page describes the formal of the file, and how it is loaded.

# smartrack.toml Format

Example TOML File

```toml
################################################################################
## Definition of SmartRack Servers and how to connect to them
################################################################################
[smartrack_servers]

[smartrack_servers.ServerA]
description = "Long description for ServerA"
url = "https://<url>"

[smartrack_servers.ServerA]
description = "Long description for ServerB"
url = "https://<url>"

################################################################################
## Properties to manage a SmartRack device
################################################################################
[manage]
usernames = [ "user1", "user2" ]
passwords = [ "pass1", "pass2" ]

# Commands to collect/erase-config/restart a router
[manage.router]
collect = [ "sh run", "sh ip int brief", "sh ip route" , "sh access-lists", "sh ip dhcp binding", "sh ip dhcp pool", "sh ip ospf neighbour", "sh ip ospf" ]
erase = [ "erase startup-config", "", "" ]
restart = [ "reload", "", "", "no", "", "" ]

# Commands to collect/erase-config/restart a switch
[manage.switch]
collect = [ "sh run", "sh ip int brief", "sh vlan brief", "sh int trunk", "sh port-security", "sh spanning-tree" ]
erase = [ "erase startup-config", "", "", "delete vlan.dat", "", "", "" ]
restart = [ "reload", "", "", "no", "", "" ]

# Commands to collect/erase-config/restart an ASA firewall
[manage.asa]
collect = [ "sh run", "sh ip int brief" ]
erase = [ "write erase", "", "" ]
restart = [ "reload", "", "", "no", "", "" ]

################################################################################
## Configuration options to manage exam collection
################################################################################
[skills]
base_dir = "<put_directory_here>"
semester_map = [ "Sum", "Sum", "Sum", "S1", "S1", "S1", "S1", "S1", "S2", "S2", "S2", "S2" ]
information_file = "<filename>.toml"
requirements_file = "<filename>.ini"
```
## SmartRack Servers Section - `smartrack_servers`

The `smartrack_servers` section of the TOML file contains details to access and download information from all available SmartRack servers.
This section contains a dictionary mapping server shortnames/descriptions to a dictionary mapping parameters to values. All shortnames (in the example above written as `ServerA` and `ServerB`) should be relatively short as they will be used by the UI functions of the library to create menu items from.

Each **server** must contain two parameters:

| Key         | Value |
| :---------- | :---- |
| description | Long description of the SmartRack server to provide detailed information to the user. Used both during server selection and when reporting problems to allow the user to quickly locate which room the troublesome device resides in. |
| url         | Web URL to download and access the list of currently booked devices, and login parameters (server name, username, password) from SmartRack. At Swinburne, this URL typically ends with `/get_all.php` |

## Manage Devices Section - `manage`

The `manage` section of the TOML file contains details to allow automated control of actions on the SmartRack devices. This section contains a multi-level dictionary mapping keys to values.

### `usernames` key

The `usernames` key must map to a value of a list of strings containing a range of usernames to try while attempting to enter `enable` mode on the device.

If only one username is present, it must be entered as a list: `usernames = [ "user1" ]`

If no usernames are present, it must be entered as a list: `usernames = []`

The `usernames` is optional. If not provided, a default value of `usernames = []` will be used.

See the end of the next sub-section for how this field is used.

### `passwords` key

The `passwords` key must map to a value of a list of strings containing a range of passwords to try while attempting to enter `enable` mode on the device.

If only one password is present, it must be entered as a list: `passwords = [ "pass1" ]`

If no passwords are present, it must be entered as a list: `passwords = []`

The `passwords` is optional. If not provided, a default value of `passwords = []` will be used.

When attempting to enter enable mode, if a username and/or password is requested by the device, the SmartRack library will cycle through every combination of the provided usernames/passwords before determining that accessing the device is not possible.

### Device type sub-sections

All other sub-types of `manage` define the different device-types, and actions to perform on those devices. The sub-type names are used to attempt a fuzzy match on the device information downloaded from SmartRack to auto-determine the device type, and the actions to perform on the device.

Each sub-type maps actions to a list of commands to execute on the device (after entering `enable` mode). Further actions can be added, but the basic swinburne-smartrack library only handles three actions at present. If you wish to handle more actions, you will need to extend the basic library functionality.

The current SmartRack deployment at Swinburne has three types of devices, `router`, `switch`, and `asa`, these are all listed in the example file above.

For each device, there are three actions, each of which must be entered as a list of strings indicating commands to execute:
| Key         | Value |
| :---------- | :---- |
| collect | Commands to run and collect the output of for this type of device when collecting an exam. |
| erase   | Commands to run when clearing all configurations from a device. If the device has other prompts with default values to accept, place the requisite number of empty strings (`""`) in the list. The example above contains actual requirements for Cisco devices. |
| restart | Commands to run when restarting a device. If the device has other prompts with default values to accept, place the requisite number of empty strings (`""`) in the list. The example above contains actual requirements for Cisco devices. |

## Skills Exam Collection Section - `skills`

The `skills` section of the TOML file contains details to tell the `skills_collect` application what files/directories to create when running a Skills Exam. This section contains a dictionary mapping parameters to values, all the listed parameters must be present:

| Key                 | Type            | Value |
| :------------------ | :-------------- | :---- |
| `base_dir`          | String          | The top-level directory which will host all Skills Exam collection. This should be a fully qualified path. |
| `semester_map`      | List of Strings | List of exactly 12 strings mapping each month to a Semester. Part of the session collection directory structure includes a directory names YYYY_SS where YYYY always maps to the current year and SS maps to one of the strings in this list based on the current month. |
| `information_file`  | String          | A TOML file will be created in the student collection directory containing all pertinent information about the exam for this student. The filename will be equal to this parameter. |
| `requirements_file` | String          | When collecting, the solution/requirements for the exam must be provided so that it can later be marked. The collection program will make a copy of this file in the student collection directory. The filename used for the copy will be equal to this parameter, allowing the marking program to always know the correct file to use. |

