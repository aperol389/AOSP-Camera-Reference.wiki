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

