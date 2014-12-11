### 'No Intel chipset found' :

Locate the id of your chipset:
```bash
lspci -vvv -nn | grep ISA
```

My output is :
```bash
00:1f.0 ISA bridge [0601]: Intel Corporation B75 Express Chipset LPC Controller [8086:1e49] (rev 04)
```

The name of my device B75 and the id is ***1e49*** (end of the line).
So now open the following file :

```bash
gedit ~/rtai/base/arch/x86/calibration/smi-module.c
```bash

And add the name and id of your device as the other ones in the file. For example :

```c
#ifndef PCI_DEVICE_ID_INTEL_B75
#define PCI_DEVICE_ID_INTEL_B75  0x1e49
#endif
```bash

AND

```c
{ PCI_DEVICE(PCI_VENDOR_ID_INTEL, PCI_DEVICE_ID_INTEL_B75) },
```bash


Save, re-compile and re-install:
```bash
sudo make install
```


You should now see "Enabling SMI workaround" when you insert the rtai_smi module.
