HIDL是用于指定HAL和其用户之间的接口描述语言（IDL），从更广泛的意义上来说，HIDL是用于在可以独立编译的代码库之间进行通信的系统。
HIDL旨在用于进程间通信（IPC）。进程之间的通信采用Binder机制。
# HIDL设计
HIDL的目标是，可以在无需重新构建HAL的情况下替换框架。HAL将由供应商或SOC制造商构建，并放置在设备的/vendor分区中，这样一来，就可以在其自己的分区中通过OTA替换框架，而无需重新编译HAL。

软件包前缀和位置：
|android.hardware.* | hardware/interfaces/*|
|-|-|
|android.frameworks.* | frameworks/hardware/interfaces/*|
|android.system.* | system/hardware/interfaces/*|
|android.hidl.* | system/libhidl/transport/*|

```
interface IBar extends IFoo { // IFoo is another interface
// embedded types
struct MyStruct {/*...*/};
// interface methods
create(int32_t id) generates (MyStruct s);
close();
};
```
# 服务和数据转移
本部分介绍了如何注册和发现服务，以及如何通过调用**.hal**文件内的接口中定义的方法将数据发送到服务。
## 注册服务
HIDL接口服务器（实现接口的对象）可注册为命名的服务。注册的名称不需要与接口或软件包名称相关。如果没有指定名称，则使用名称“default”；这应该用于不需要注册同一接口的两个实现的HAL。例如，在每个接口中定义的服务注册的C++调用是：
```
status_t status = myFoo->registerAsService();
status_t anotherStatus = anotherFoo->registerAsService("another_foo_service");
```
HIDL接口的版本包含在接口本身中。版本自动与服务注册关联，并可通过每个HIDL接口上的方法调用。
```
android::hardware::IInterface::getInterfaceVersion()
```
进行检索。服务器对象不需要注册，并可通过HIDL方法参数传递到其他进程，相应的接收进程会对服务器进行HIDL方法调用。
## 发现服务
客户端代码按名称和版本请求给定的接口，并对所需的HAL类调用getService：
```
// C++
sp<V1_1::IFooService> service = V1_1::IFooService::getService();
sp<V1_1::IFooService> alternateService = V1_1::IFooService::getServer("another_foo_service");
```

```
PACKAGE=android.hardware.nfc@1.0
LOC=hardware/interfaces/nfc/1.0/default
m -j hidl-gen
hidl-gen -o $LOC -Lc++-impl -randroid.hardware:hardware/interfaces \

```


