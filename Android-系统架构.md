### Binder IPC
### Hardware abstraction layer(HAL)
A HAL defines a standard interface for hardware vendors to implement, which enables android to be agnostic about lower-level driver implementations.
### HAL interface definition language(HIDL)
Android 8.0 re-architected the android OS framework(in a project known as _**Treble**_) to make it easier, faster, and less costly for manufacturers to update devices to a new version of android.

In Android 8.0 and higher, the lower-level layers are rewritten to adopt a new, more modular architecture.
Devices running Android 8.0 and higher must support HALs written in HIDL, with a few exceptions listed below. These HALs can be binderized or passthrough. In Android R, HALs written in AIDL are also supported. All AIDL HALs are binderized.

