## camera3_stream_configuration
include <camera3.h>  
[Data Fields]  
uint32_t num_streams  
camera3_stream_t** streams  
uint32_t operation_mode

[Detailed Description]
camera3_stream_configuration_t:
A Structure of stream definitions, used by configuration_streams().This structure defines all the output streams and the reprocessing input stream for the current camera use case.

[Field Documentation]
*uint32_t num_streams*
The total number of streams requested by the framework. This includes both input and output streams.The number of streams will be at least 1, and there will be at least one output-capable stream.  
**uint32_t operation_mode**
The operation mode of streams in this configuration, one of the value defined in **camera3_stream_configuration_mode_t**.The HAL can use this mode as an indicator to set the stream property.(e.g., camera3_stream->max_buffers) appropriately. For example, if the configuration is CAMERA3_STREAM_CONFIGURATION_CONFSTRAINED_H the HAL may want to set aside more buffers for batch mode operation.  
camera3_stream_t** stream  
defining the input/output configuration for the camera HAL device.
