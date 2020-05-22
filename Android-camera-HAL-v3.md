* Based on capture requests, each of which translate to a captured image in one or more buffers.
- The full capture configuration is part of the request.
* User queues capture requests to the device and receives completed requests back later on.

## Device usage flow from camera framework towards HAL
1. Open the device.  
camera_module_t.common->open()
2. camera3_device_t->ops->initialize()
3. Configure the streams.  
camera3_device_t->configure_streams()
4. Allocate stream buffers.  
camera3_device_t->ops->register_stream_buffers()
5. Construct a capture request and send it to HAL.  
camera3_device_t->ops->process_capture_request()
6. HAL notifies the framework of a started capture request.  
camera3_callback_ops->notify()
7. HAL notifies the framework of a finished capture request.  
camera3_callback_ops->process_capture_request()
8. Jump back to 5 or continue.
9. camera3_device_t->common->close() may be called to close the device.
