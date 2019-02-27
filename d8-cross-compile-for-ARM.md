**1. install toolchain**
```
$ sudo apt install gcc-arm-linux-gnueabihf
$ sudo apt install g++-arm-linux-gnueabihf
```
**2. configure**
```
$ ./tools/dev/v8gen.py arm.release
$ cd out.gn/arm.release
```
**3. `args.gn` setup**
```
$ cat args.gn
is_debug = false
target_cpu = "arm"
v8_target_cpu = "arm"
is_component_build = false
v8_use_snapshot = false
use_sysroot = false
use_custom_libcxx = false
is_clang = false
```
**4. build**
```
$ ninja d8
```