```
service vendor.camera-provider-2-4 /vendor/bin/hw/android.hardware.camera.provider@2.4-service
    interface android.hardware.camera.provider@2.4::ICameraProvider legacy/0
    class hal
    user cameraserver
    group audio camera input drmrpc
    ioprio rt 4
    capabilities SYS_NICE
    task_profiles CameraServiceCapacity MaxPerformance
```
* service关键字表示要定义一个service
* vendor.camera-provider-2-4 => 是这个service的名字
* /vendor/bin/hw/android.hardware.camera.provider@2.4-service => 是这个service的可执行文件路径
* android.hardware.camera.provider@2.4::ICameraProvider =>接口
* legacy/0 service注册名字
* class hal => service类别
* user cameraserver => 服务的使用者
* ioprio rt 4 => (有需要后面补）
* capabilities SYS_NIC => (有需要后面补）
* task_profiles CameraServiceCapacity MaxPerformance