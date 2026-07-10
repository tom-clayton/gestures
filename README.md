# zephyr-gestures

A Zephyr gesture recognition library. Connects to an lsm6ds3tr accelerometer to recognise gestures.

## Installation

The following .c files must be included in the CMakeLists.txt:

 - gestures.c
 - lsm6ds3tr.c

As well as the following library's include folders:

 - zephyr-gestures
 - lsm6dstr
 - i2c-wrapper

The following config flag must be set in the proj.conf file:

```conf
CONFIG_I2C=y
```


## Usage

Requires the accelerometer to be setup in the device tree with alias 'accelerometer'.

A callback function that accepts a 'gesture' structure should be passed to the initialisation function.

```C
struct gesture {
  gesture_type type;
  uint64_t timestamp;
};
```

```C
int gesture_init(void (*callback)(struct gesture));
```

The gesture 'mode' selects which type of gestures are detected as follows:

- MODE_6D
    - Orientation change
    - Double twist
- MODE_TAP
    - Double Tap


```C
void gesture_select_mode(gesture_mode new_mode);
```

The i2c bus that the accelerometer is on is not checked at startup, this must be done independently.

