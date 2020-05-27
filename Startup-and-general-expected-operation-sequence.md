1. Framework calls _**camera_module_t->common.open()**_, which returns a _**hardware_device_t**_ structure.
2. Framework inspects the hardware_device_t->version field, and instantiates the appropriate handler for that version of the camera hardware device. In case the version is CAMERA_DEVICE_API_VERSION_3_0, the device is cast to a camera3_device_t.
3. Framework calls **camera3_device_t->ops->initialize()** with the framework callback function pointers. This will only called this one time after open(), before any other functions in the ops structure are called.
4. The Framework calls **camera3_device_t->ops->configure_streams()** with a list of input/output streams to the HAL device.
5. <= CAMERA_DEVICE_API_VERSION_3_1:
The framework allocates grallo buffers and calls **camera3_device_t->ops->register_stream_buffers()** for at least one of the output streams listed in configure_streams. The same stream is registered only once.

>= CAMERA_DEVICE_API_VERSION_3_2:
The buffer_handle_t provided in the camera3_stream_buffer_t array in the camera3_capture_request_t may be new and never-before-seen by the HAL on any given new request.
6. The framework requests default settings for some number of use cases with calls to _**camera3_device_t->ops->construct_default_request_settings()**_. This may occur any time after step 3.
7. THe framework constructs and sends the first capture request to the HAL, with settings based on one of the sets of default settings, and with at least one output stream, which has been registered earlier by the framework, This is sent to the HAL with camera3_device_t->process_capture_request(). The HAL must block the return of this call until it is ready for the next request to be sent.
>= CAMREA_DEVICE_API_VERSION_3_3:
The buffer_handle_t provided in the camera3_stream_buffer_t array in the camera3_capture_request_t may be new and never-before-seen by the HAL on any given new request.
6. The framework continues to submit requests, and call construct_default_request_settings to get default settings buffers for other use cases.