# Hardware
## Boards
### Poweroid
* v2.3
* v2.3-mini
* v2.6
[_Details_](https://github.com/shuliga/poweroid-sdk-1.0/wiki/Poweroid-v2.6)
![Board Poweroid v2.6](https://raw.githubusercontent.com/shuliga/poweroid-sdk-1.0/assets/boards/Poweroid_26_r.png)
* v2.6-mini
[_Details_](https://github.com/shuliga/poweroid-sdk-1.0/wiki/Poweroid-v2.6-mini)
![Board Poweroid v2.6-mini](https://raw.githubusercontent.com/shuliga/poweroid-sdk-1.0/assets/boards/Poweroid_26_mini_w.png)
* v2.7
[_Details_](https://github.com/shuliga/poweroid-sdk-1.0/wiki/Poweroid-v2.7)
* v2.7-DIN
![Board Poweroid v2.6-mini](https://raw.githubusercontent.com/shuliga/poweroid-sdk-1.0/assets/boards/Poweroid_27_din_wr.png)
### Connectivity
* Bluetooth master HC-05
* Bluetooth slave HC-06
* Radio 433MHz HC-12 SI4463
### Relay
* v1.1
### Relay Duo
* v1.0
* v1.0-DIN
![Board Poweroid v2.6-mini](https://raw.githubusercontent.com/shuliga/poweroid-sdk-1.0/assets/boards/Poweroid_Relay_Duo_wr.png)
### Controller
* v2.0
* v2.0-DIN
***
# Interface
## Commands
* `get_ver` Returns device name.
* `get_dht` Returns temperature and humidity sensor text value if installed otherwise '--'.
* `get_state_{N}` Returns state step.
* `disarm_state_{N}:{0|1}` Disarms (1) or enables (0) state for processing. Enabled state is set to inital step.
* `get_prop_{N}` Returns popperty value.
* `set_prop_{N}:{int}` Sets propperty value.
* `load_props` Loads poperties settings from EEPROM in run-time.
* `store_props` Stores popperties settings in EEPROM. They will be loaded on next reboot.
* `reset_props` Restores poperties facory default settings in run-time.
* `get_all_prop` Returns all popperties values.
* `get_bin_prop_{N}` **Issued by controller.**
* `set_bin_prop_{N}:{char[]}` **Issued by controller.**
* `set_relay_{N}:{0|1}` Explicitly sets relay's state. Usually issued automatically.
* `remote_state` Translates remote state between server and controller. **Issued automatically**.
_Omitted when built with SAVE_RAM:_
* `get_all_state` Returns all states.
* `get_all_sensor` Returns all sensors values.
* `get_all_relay` Returns all relays states.
_Enabled if ALLOW_TOKED flag is set:_
* `set_token:{int}` Sets device's token value. The device will comminicate only if the same token is passed to it.
* `pass_token:{int}` Passes token to device. The device will enable communication channel if the token value is the same as set on it.
## Status
If communication is allowed, the device sends out status message every 4 seconds.

**Sample**  `remote_state {host|server},{pops size},{default prop},{banner mode},{banner text | gauge info}`
## Flags
Flags define communication abilities or special periferial modes.
They are set during MCU programming or via controller.
Flags a stores in bitwise format, from lowest to highest
1. `RELAY_ON_LOW` Set for relays that triggers ON on LOW logical input.
2. `REMOTE_ENABLE` Enables remote communication.
3. `REMOTE_SERVER` Sets device mode to server. Used with REMOTE_ENABLE.
4. `TOKEN_ENABLE` Enables communicatiom mode by token. Used with REMOTE_ENABLE, REMOTE_SERVER.
5. `LOW_SPEED` Lowers communication serial port speed to 9600 baud. Used for long range radio modules.
6. `REF_1V1` Sets analog pin referrence volatge level to 1.1V (internal).

**Sample** Flags: REMOTE_ENABLE | REMOTE_SERVER = 00000110 = 6
***
# SDK