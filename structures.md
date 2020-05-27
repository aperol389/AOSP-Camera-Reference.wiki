```
typedef struct mm_camera_obj {
	uint32_t		my_hdl;
	int		        ref_count;
	int32_t			ctrl_fd;
	int32_t			ds_fd;
	mm_channel_t		ch[MM_CAMERA_CHANNEL_MAX];
	mm_camera_evt_obj_t	evt;
	mm_camera_poll_thread_t	evt_poll_thread;
	mm_camera_cmd_thread_t	evt_thread;
	mm_camera_vtbl_t	vtbl;

	mm_camera_event_t	evt_rcvd;
	uint32_t		sessionid;

	uint8_t			my_num;
	struct mm_camera_obj *	master_cam_obj;
	uint8_t 		num_s_cnt;
	struct mm_camera_obj *	aux_cam_obj[MM_CAMERA_MAX_AUX_CAMERA];	
}mm_camera_obj_t;
```
```
typedef struct mm_channel {
	uint32_t                 my_hdl;
	mm_channel_state_type_t  state;
	
	mm_channel_bundle_t      bundle;

	uint32_t                 pending_cnt;
	uint32_t                 pending_retro_cnt;

	mm_camera_req_buf_type_t req_type;

	uint32_t                 bWaitForPrepSnapshotDone;

	uint32_t                 unLockAEC;

	uint8_t                  stopZslSnapshot;

	mm_camera_cmd_thread_t   cmd_thread;

	mm_camera_cmd_thread_t   cb_thread;

	mm_camera_poll_thread_t  poll_thread[MM_CAMERA_CHANNEL_POLL_THREAD_MAX];

	mm_stream_t              streams[MAX_STREAM_NUM_IN_BUNDLE];
	struct mm_camera_obj     *cam_obj;
}
```
```
typedef struct mm_stream {
    uint32_t                  my_hdl; /* local stream id */
    uint32_t                  server_stream_id; /* stream id from server */
    int32_t fd;
    mm_stream_state_type_t    state;

    /* stream info*/
    cam_stream_info_t         *stream_info;

    /* padding info */
    cam_padding_info_t        padding_info;

    /* offset */
    cam_frame_len_offset_t    frame_offset;

    pthread_mutex_t           cmd_lock; /* lock to protect cmd_thread */
    mm_camera_cmd_thread_t    cmd_thread;

    /* dataCB registered on this stream obj */
    uint8_t                   is_cb_active;
    pthread_mutex_t           cb_lock; /* cb lock to protect buf_cb */
    mm_stream_data_cb_t       buf_cb[MM_CAMERA_STREAM_BUF_CB_MAX];

    /* stream buffer management */
    pthread_mutex_t           buf_lock;
    uint8_t                   total_buf_cnt; /*Total number of buffer including slave*/
    uint8_t                   buf_num; /* num of buffers for this stream */
    uint8_t                   buf_idx; /* starting buffer index */

    mm_camera_buf_def_t*      buf; /* ptr to buf array */
    mm_stream_buf_status_t    buf_status[CAM_MAX_NUM_BUFS_PER_STREAM]; /* ptr to buf status array */

    uint8_t                   plane_buf_num; /* num of plane buffers allocated  Used only in Batch mode*/
    mm_camera_buf_def_t       *plane_buf; /*Pointer to plane buffer array Used only in Batch mode */
    int32_t                   cur_buf_idx; /* Current container buffer active filling. Used only in Batch mode*/
    uint8_t                   cur_bufs_staged; /*Number of plane buf freed by HAL for this usr buf*/

    /* reference to parent channel_obj */
    struct                    mm_channel* ch_obj;

    uint8_t                   is_bundled; /* flag if stream is bundled */

    /* reference to linked channel_obj */
    struct                    mm_channel* linked_obj;
    struct                    mm_stream * linked_stream; /* original stream */
    uint8_t                   is_linked; /* flag if stream is linked */

    mm_camera_stream_mem_vtbl_t      mem_vtbl; /* mem ops tbl */
    mm_camera_map_unmap_ops_tbl_t    map_ops;

    int8_t                           queued_buffer_count;

    /*latest timestamp of this stream frame received & last frameID*/
    uint32_t                         prev_frameID;
    nsecs_t                          prev_timestamp;

    /* Need to wait for buffer mapping before stream-on*/
    pthread_cond_t                   buf_cond;

    struct mm_stream                 *master_str_obj; /*Master stream of this stream*/
    uint8_t                          num_s_cnt;
    struct mm_stream                 *aux_str_obj[MM_CAMERA_MAX_AUX_CAMERA];  /*aux stream of this stream*/
    mm_frame_sync_t                  frame_sync;
    uint8_t                          is_res_shared;
} mm_stream_t;
```


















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
