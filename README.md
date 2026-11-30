AS XNU STAGE 18: fbcon mapping returned
AS XNU STAGE 20: kprintf startup complete
AS XNU PANIC: machine_routines.c:3414 Assertion failed: _unsafe_kernel_text_initialized at pc 0xfffffff007cb5bf0, lr 0xfffffff007554610 (saved state: 0xfffffffbb74905f0)
  x0: 0x000000000000001a x1: 0xfffffff95da736f0 x2: 0x000000003001244f x3: 0xfffffff007553690
  x4: 0x0000000000000070 x5: 0x0000000000000073 x6: 0x0000000000000000 x7: 0xfffffffbb7490980
  x8: 0xfffffff0072d03f4 x9: 0x0000000000000001 x10: 0xfffffff008237f78 x11: 0x0000000000000000
  x12: 0xfffffff95dbb3000 x13: 0x0000000200000000 x14: 0xffffffffffffffff x15: 0xffffffffffffffff
  x16: 0x000000003b9aca00 x17: 0x0000000000000008 x18: 0x0000000000000000 x19: 0x000000000000001a
  x20: 0xfffffff8774e1180 x21: 0xfffffff790e4f0b0 x22: 0xfffffff007d98508 x23: 0xfffffff0071f0000
  x24: 0xfffffff0071c4e80 x25: 0xfffffff0071f0000 x26: 0x0000000000000000 x27: 0x0000000000000000
  x28: 0x0000000000000000 fp: 0xfffffffbb7490940 lr: 0xf