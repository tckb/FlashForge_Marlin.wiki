## Supported Printers
* Dreamer NX
* Dreamer 
* Inventor

## How to flash

### Flashing per-compiled release versions

- The releases page contain the per-compiled  firmware binaries `marlin_*`, these are ready to be flashed to the printer.
  The suffixes indicate the printer to which it belongs to -

There's already a handy script which downloads and flashes to the printer automatically

Flashing:

```bash
$ ./install_marlin.sh <machine> <version>

...


# this will download and install the v0.7 firmware for dreamer nx.
# follow the instructions pointed in the script
$ ./install_marlin.sh dreamer_nx 0.7

```

### Flashing any firmware (manually)

For flashing a specific firmware, download the binary from the [releases page](https://github.com/tckb/FlashForge_Marlin/releases) and use the python script

As it can flash any firmware supported by the printer, you can use this to restore the stock firmware.

```bash
$ ./ff_flash_firmware.py /path/to/firmware.bin
```

**Note for windows users:**

You can use the python script to directly flash the firmware. If this is not possible you can follow the instructions here: https://github.com/moonglow/FlashForge_Marlin/issues/16 

## Restoring to Stock firmware

_This option is currently supported only on macOs_


```bash
./install_marlin.sh <machine> --restore-ff-firmware
```


**Note:**

If you encounter timeouts, restart the same process. It usually takes twice for stock firmware (see [Issue#16](https://github.com/tckb/FlashForge_Marlin/issues/16) )

## Building from source

**!! IMPORTANT !!**

_If you don't know what you are doing, do not proceed, use one of the per-compiled firmware binaries_

****!! IMPORTANT !!****

You can add/change the machine specific configs in [./configs/](https://github.com/tckb/FlashForge_Marlin/tree/fork_main/configs) and add a `ifndef` for the related configuration in the common configuration file at [./Marlin/Marlin/Configuration(_adv).h](https://github.com/tckb/FlashForge_Marlin/tree/fork_main/Marlin/Marlin) and compile it as follows - 


```bash
./build_marlin.sh dreamer_nx  #build only, use ./ff_flash_firmware.py to flash this firmware


....

./build_marlin.sh dreamer_nx --flash # build and flash to printer directly

```




