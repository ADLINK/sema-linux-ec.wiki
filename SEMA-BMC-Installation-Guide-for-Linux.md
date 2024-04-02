## 1. Installing build-essential packages

Install build-essential packages and download and compile SEMA-BMC source code by executing the following commands in the terminal.

```sh
$ sudo apt-get update && sudo apt upgrade
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture1.png"
</p>

```sh
$ sudo apt-get install build-essential git hexer i2c-tools
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture2.png"
</p>


```sh
$ sudo apt-get install uuid-dev
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture3.png"
</p>


> **Note:** For Ubuntu kernel versions greater than 6.5.0-18-generic (like Ubuntu 22.04.04), gcc-12 needs to be manually installed. To install gcc-12, execute the following command.

```sh
$ sudo apt-get install gcc-12
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture4.png"
</p>



## 2. Load the i2c driver

Extract the downloaded zip file i2c_i801_54.zip. Navigate to the file directory and execute the following commands.




## 3. Cloning and compiling the SEMA BMC

Clone the SEMA source code from the ADLINK GitHub.

```sh
$ git clone https://github.com/ADLINK/sema-linux.git -b sema-bmc
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture5.png"
</p>


Go to the cloned source code directory.

```sh
$ cd sema-linux
```

Execute the command to compile and install the SEMA BMC. You could see some warning messages during the compilation, so omit them.

```sh
$ sudo make
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture6.png"
</p>


Stay in the same directory, and you can install the SEMA BMC.

```sh
$ sudo make install
```

<p align="center">
<img src="SEMA BMC Installation Guide for Linux.assets/Picture7.png"
</p>




## 4. Probing the kernel modules

After installing the SEMA, you need to probe the required kernel modules.

```sh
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
