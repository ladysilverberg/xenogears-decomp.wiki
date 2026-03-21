## Building the project
To build the project according to these instructions, you will need Linux. If you are on Windows, you can install and use WSL2. Specifically, the instructions assumes you are using a debian-based distro such as Ubuntu.

### Install system packages
Run the following commands on the terminal to install the packages required for building the project.
```bash
sudo apt update
sudo apt install git make binutils-mips-linux-gnu cpp-mips-linux-gnu python3 python3-pip python3-venv
```

#### Arch
The MIPS packages are in [AUR](https://aur.archlinux.org/), so you'll need an
[AUR helper](https://wiki.archlinux.org/title/AUR_helpers). Example uses `paru`.
```bash
sudo pacman -S git make python python-pip
paru -S mipsel-linux-gnu-binutils mipsel-linux-gnu-gcc
```

### Clone the repository
Next, you need to download the project to your system. Do this by cloning the repository with the following command:
```bash
git clone --recursive https://github.com/ladysilverberg/xenogears-decomp.git
```

### Install Python packages
In addition to the system packages we installed, we need to install the python packages required for building as well. We will do this using a virtual environment.

```bash
cd xenogears-decomp
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

Note that each time you open a new terminal, you will need to active your virtual environment. You can do this by navigation to the directory of the project and running `source .venv/bin/activate` again.

### Set up the ROM
You need to bring your own ROM. The version currently targeted by the project is SLUS 006.64. The target hashes for the binaries and overlays can be found [here](https://github.com/ladysilverberg/xenogears-decomp/blob/main/config/checksum.sha).

If you dump the CD, you should have a .BIN and .CUE file. To get the binary, you can mount the CD image and copy it to the `disc` folder in the project. If you are on Windows and are unsure of how to mount, you can download and use WinCDEmu and follow their tutorial to mount. On your Linux terminal, please run `sha1sum disc/SLUS_006.64` and verify that the hash is the same as the one above.

### Extracting overlays
In addition to the main binary, Xenogears contains several overlays. Overlays are explained more [here](https://github.com/ladysilverberg/xenogears-decomp/wiki/Getting-started#what-are-overlays), but in summary you will need them to build the entire project.

In order to extract the overlays, use [this script](https://github.com/ladysilverberg/xenogears-decomp/blob/main/tools/scripts/extract_overlays.py). From dumping the disc, you should have a BIN file. Copy the script to where that BIN file is located and rename the BIN file to `Xenogears.bin`. Then, run `python3 extract_overlays.py` in a terminal while you are inside that directory. This should extract and decompress the overlays from the disc. You can then put the supported decompressed overlays into the `disc` directory in the project.

### Build and match
Run `make check` to build and check that the built binary matches the original one. If everything goes as expected, you should see `build/out/SLUS_006.64: OK` when building is done.

Additional Make commands:
* `build`: Builds the executable and overlays without checking if it's matching.
* `check`: Builds the executable and overlays. After compilation, it compares checksums with the original files.
* `clean`: Cleans up all build-related files.
* `objdiff-config`: Generates JSON config for objdiff.
* `report`: Generates progress report.

#### For users not on X86-64 Linux
Our metabuild system Gears comes only with prebuilt binaries for X86-64 Linux in the repository. If you are using another system or architecture or just want to compile your own binary, you need to run `cargo build --release` from inside the `tools/gears` directory. For this to work you need to have [Rust](https://rust-lang.org/learn/get-started/) installed on your system.

***

## What now?
Now that you have a matching build, you are ready to contribute!
Have a look at [our guide to getting started](https://github.com/ladysilverberg/xenogears-decomp/wiki/Getting-started) or [read about how you can contribute](https://github.com/ladysilverberg/xenogears-decomp/wiki#contributing).
