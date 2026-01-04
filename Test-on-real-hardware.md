# Steps to launch the kernel on real devices:
## STEP 1
Select a target name for your device, such as `f429disco`.

In this guide, we assume its name is `example_device` with vendor name "f429disco".

Create `example_device` directory in "platform" and `f429disco`
directory in "cmsis" directory.

Create "include" and "src" directory in `platform/example_device/`


## STEP 2
Introducing your CMSIS for your target, where it should be in the [mbed repo](https://github.com/ARMmbed/mbed-os/tree/master/cmsis).

For example, the CMSIS for STM32F429i-discovery could be found [here](https://github.com/ARMmbed/mbed-os/tree/master/targets/TARGET_STM/TARGET_STM32F4/TARGET_STM32F429xI).

We only need ".h" files, do not copy any ".c" files.

Put the header files into `cmsis/f429discoexample_device`.

[cmsis](https://github.com/TibaChang/cmsis) is a submodule in this project, maintianed by [Tiba Chang](https://github.com/TibaChang).

`NOTE:` 
You may encounter some error messages during building binary for your target.
You need to solve it mannually.
Usually, some files may be missing caused by some specific "define".
You could just comment out that definition to resolve this problem.


## STEP 3
This is the most difficult part.

You have to implement the files in `platform/example_device/include/` and
`platform/example_device/src/`.

According to different device vendor(such as STMicroelectronics, NXP, etc), the
implementation is very different.

Please look into the current example:`f429disco`,and you will figure it out!

The function interface must be as same as the function interface in
"platform/STM32F429/inc/" due to this is HAL for the entire project.


## STEP 4
Add your target rules into Makefile.

Please look the example `f429disco` in the Makefile.

Most of the rules are reusable,so all you need is copy-n-paste, modifying the
variable/target name and knowing what gcc arguments suit your target!

- `rules.mk` 
  - You should `NOT` modify this file!
  - All of the rules are encapsulated into macro, used in `Makefile`.
- `Makefile`:
  - If your device vendor name does not exist, create new variable and
    assign a name to it!
    - E.g.`STM32 := STM32`
  - Add your device name
    - E.g.`STM32F429_DEVICE := f429disco`
  - Check your device CPU type(Cortex-M3/4)
    - In `target_using_CM4_list`
  - Will you use CMSIS?
    - If NOT,add to `target_NOT_using_CMSIS_list`
  - Use the predefined macro to produce the corresponding directory and
    device specific variable(device name,vendor name)
    - E.g. `$(eval $(call eval_all_variable,$(STM32F429_DEVICE),$(STM32)))`
    - The `vendor name` is used in the `cmsis` directory name. They must be
      associated with each other.
  - Use the predefined macro to produce the corresponding GCC commands
    - E.g.: `$(eval $(call eval_build_command,$(STM32F429_DEVICE)))`
    - This will derive lots of variables that you don't see in the `Makefile`.
  - Add your device name to `all`
    - In the specific form:`$($(YOUR_DEVICE_NAME)_TARGET)` , this variable
      will be automatic derived by `rules.mk`
    - E.g.: `$($(STM32F429_DEVICE)_TARGET)`


## STEP 5
Congratulations!

Now, you can try the "Available commands" in this README.