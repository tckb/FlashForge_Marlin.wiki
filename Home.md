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
$ ./install_marlin.sh <<machine>> <version>

...


# this will download and install the v0.7 firmware for dreamer nx.
# follow the instructions pointed in the script
$ ./install_marlin.sh dreamer_nx 0.7

```

### Flashing any firmware (manually)

For flashing a specific firmware, you can directly use the python script.
As it can flash any firmware supported by the printer, you can use this to restore the stock firmware.

```bash
$ ./ff_flash_firmware.py /path/to/firmware.bin
```

## Restoring to Stock firmware

_This option is currently supported only on macOs_


```bash
./install_marlin.sh <machine> --restore-ff-firmware
```

