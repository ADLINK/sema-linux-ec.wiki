## 1. Installing build-essential packages

Install build-essential packages and download and compile SEMA-BMC source code by executing the following commands in the terminal.

```bash
$ sudo apt-get update && sudo apt upgrade
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture1.png"
</p>

```bash
$ sudo apt-get install build-essential git hexer i2c-tools
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture2.png"
</p>


> **Note:** For Ubuntu kernel versions greater than 6.5.0-18-generic (like Ubuntu 22.04.04), gcc-12 needs to be manually installed. To install gcc-12, execute the following command.

```bash
$ sudo apt-get install gcc-12
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture4.png"
</p>


## 2. Cloning and compiling the SEMA BMC

Clone the SEMA source code from the ADLINK GitHub.

```bash
$ git clone https://github.com/ADLINK/sema-linux.git -b sema-bmc
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture5.png"
</p>


Go to the cloned source code directory.

```bash
$ cd sema-linux
```

## 3. Load the i2c_i801 driver

To access SEMA in BMC boards, ADLINK’s i2c_i801 driver must be installed before installing SEMA driver modules.

Unload the i2c_i801 driver, which was loaded during boot.

```bash
$ sudo rmmod i2c_i801
```

Enter the path of the ‘i2c-smbus-drivers’ directory. This i2c-smbus-drivers directory contains i2c_i801 drivers supported for specific kernels.

```bash
$ cd i2c-smbus-drivers 
```

Go to the i2c-smbus-X.XX file corresponding to the Linux kernel version used. In this case, navigate to i2c-smbus-5.4 if your Linux kernel is version 5.4

```bash
$ cd i2c-smbus-5.4
```

Execute the make command to compile the driver.

```bash
$ sudo make
```

Load the i2c-i801 driver now.

```bash
$ sudo insmod i2c-i801.ko
```

## 4. Compiling SEMA BMC

Leave the i2c_smbus_drivers directory. Navigate to the sema-linux directory

```bash
$ cd ../..
```

Run the command to compile and install the SEMA BMC. There may be some warning messages during compilation, so ignore them.

```bash
$ sudo make
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture6.png"
</p>


Stay in the same directory, and you can install the SEMA BMC.

```bash
$ sudo make install
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture7.png"
</p>




## 5. Probing the kernel modules

After installing the SEMA, you need to probe the required kernel modules.

```bash
$ sudo modprobe -a adl-bmc adl-bmc-boardinfo adl-bmc-vm adl-bmc-wdt adl-bmc-hwmon adl-bmc-nvmem adl-bmc-bklight adl-bmc-i2c
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture8.png"
</p>

## 5. Installation path

The installation will be on your board in the following path.

| **File**     | **Description**                                           |
| ------------ | --------------------------------------------------------- |
| libsema.so   | EAPI library is located under **/usr/lib/**               |
| semautil     | SEMA command line utility is located  under /**usr/bin/** |
| SEMA modules | SEMA  driver modules are located under **/usr/bin/**      |
