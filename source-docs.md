# Source Code Documentation

---

## The Curl Class
The Curl classes uses the libcurl C library to interact with the server when sending the data recorded by an attached sensor.

### Constructor
The constructor defines `doDisplayMessages` to true.

### Destructor
The destructor calls notes to the standard output stream that a Curl object is being destroyed and then calls [`curl_global_cleanup()`](https://curl.haxx.se/libcurl/c/curl_global_cleanup.html), if initialised.

### bool doDisplayMessages
A public field that determines whether messages are displayed from within functions, describing execution details and success.

### bool initialise()
Initialises the Curl object. This calls [`curl_global_init()`](https://curl.haxx.se/libcurl/c/curl_global_init.html) and sets a private bool (`isInitialised_`) to true.

Returns whether initialisation succeeded or not.

### bool postStringTo(const std::string& data, const std::string& destination)
Sends a string (`data`) to a server (`destination`) using POST over HTTP.

Requires `this.initialise()` to be called.

Returns whether the post operation succeeded or not.

---

## The IMUReading Structure
The IMUReading struct is used by the IMUController class to return information retrieved by the IMU sensor,

### struct IMUReading
 * float temperature
 * float humidity

## The IMUController Class
The IMUController class uses the RTIMULib library to interact with a sensor and return the humidity and temperature recorded by it.

### Constructor
The IMUController class has an empty constructor.

### Destructor
The destructor calls notes to the standard output stream that an IMUController object is being destroyed.

### bool initialise()
Initialises the IMUController instance. This defines [`RTIMUSettings`](https://github.com/RPi-Distro/RTIMULib/blob/master/RTIMULib/RTIMUSettings.h), [`RTIMU`](https://github.com/RPi-Distro/RTIMULib/blob/master/RTIMULib/IMUDrivers/RTIMU.h) and [`RTHumidiy`](https://github.com/RPi-Distro/RTIMULib/blob/master/RTIMULib/IMUDrivers/RTHumidity.h) typed private fields and checks that a valid sensor is connected.

Returns whether initialisation succeeded or not.

### IMUReading read()
Gets the current humidity and temperature recorded by the sensor.

Requires this.initialise() to be called.

Returns an `IMUReading` struct that contains the recorded information. If either value cannot be retrieved, they will be returned as -1.

---
