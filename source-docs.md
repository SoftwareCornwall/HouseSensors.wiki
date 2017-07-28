# Source Code Documentation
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

### bool postStringTo(const std::string& data, const std::string& destination)
Sends a string (`data`) to a server (`destination`) using POST over HTTP.

Requires `this.initialise()` to be called and an internet connection.
