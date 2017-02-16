# KernelAddressSanitizer (KASAN)

## Overview

KernelAddressSanitizer (KASAN) is a dynamic memory error detector. It provides
a fast and comprehensive solution for finding use-after-free and out-of-bounds
bugs in Linux kernel.

Currently KASAN supports x86_64 architecture and SLUB allocator.

KernelAddressSanitizer:
 * Is based on compiler instrumentation (fast)
 * Detects OOB for both writes and reads
 * Provides strong UAF detection (based on delayed memory reuse)
 * Does prompt detection of bad memory accesses
 * Prints informative reports

## Details

Repository: https://github.com/google/kasan

Project mailing list: [kasan-dev@googlegroups.com](https://groups.google.com/forum/#!forum/kasan-dev), which you can subscribe to either with an google account or by sending an email to kasan-dev+subscribe@googlegroups.com.

More extensive documentation: https://kernel.org/doc/html/latest/dev-tools/kasan.html

## Reports

To simplify reading the reports you can use our [symbolizer script](https://github.com/google/sanitizers/blob/master/address-sanitizer/tools/kasan_symbolize.py):
```
$ cat report
...
[  107.327411]  [<ffffffff8110424c>] call_usermodehelper_freeinfo+0x2c/0x30
[  107.328668]  [<ffffffff811049d5>] call_usermodehelper_exec+0xa5/0x1c0
[  107.329816]  [<ffffffff811052b0>] call_usermodehelper+0x40/0x60
[  107.330987]  [<ffffffff8146c15e>] kobject_uevent_env+0x5ee/0x620
[  107.332035]  [<ffffffff8146c19b>] kobject_uevent+0xb/0x10
[  107.333108]  [<ffffffff8173bd7f>] net_rx_queue_update_kobjects+0xaf/0x150
...
```
```
$ cat report | ./kasan_symbolize.py --linux=path/to/kernel/ --strip=path/to/kernel/
...
 [<ffffffff8110424c>] call_usermodehelper_freeinfo+0x2c/0x30 kernel/kmod.c:265
 [<ffffffff811049d5>] call_usermodehelper_exec+0xa5/0x1c0 kernel/kmod.c:612
 [<ffffffff811052b0>] call_usermodehelper+0x40/0x60 kernel/kmod.c:642
 [<ffffffff8146c15e>] kobject_uevent_env+0x5ee/0x620 lib/kobject_uevent.c:311
 [<ffffffff8146c19b>] kobject_uevent+0xb/0x10 lib/kobject_uevent.c:333
 [<     inlined    >] net_rx_queue_update_kobjects+0xaf/0x150 rx_queue_add_kobject net/core/net-sysfs.c:771
 [<ffffffff8173bd7f>] net_rx_queue_update_kobjects+0xaf/0x150 net/core/net-sysfs.c:786
...
```

## Instrumentation

KASan uses compile-time instrumentation for checking every memory access,
therefore you will need a certain version of GCC >= 4.9.2

To enable KASAN configure kernel with:
```
CONFIG_KASAN = y
```
and choose between CONFIG_KASAN_OUTLINE and CONFIG_KASAN_INLINE. Outline/inline
is compiler instrumentation types. The former produces smaller binary the
latter is 1.1 - 2 times faster. Inline instrumentation requires GCC 5.0 or
latter.

Currently KASAN works only with the SLUB memory allocator.
For better bug detection and nicer report, enable CONFIG_STACKTRACE and put
at least 'slub_debug=U' in the boot cmdline.

## Trophies

https://github.com/google/kasan/wiki/Found-Bugs


## Patches

https://gist.github.com/xairy/ac1fb24d46acdecc0542

https://gist.github.com/xairy/9b05ebddd07e75d8cb92

https://gist.github.com/xairy/1427af0ab6616559a42d