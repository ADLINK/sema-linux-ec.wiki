## 1. Installing build-essential packages

Install build-essential packages and download and compile SEMA-EC source code by executing the following commands in the terminal.

```sh
$ sudo apt-get update && sudo apt upgrade
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture1.png"
</p>

```sh
$ sudo apt-get install build-essential git hexer i2c-tools uuid-dev
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture2.png"
</p>

```sh
$ sudo apt-get install uuid-dev
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture3.png"
</p>

> **Note:** For Ubuntu kernel versions greater than 6.5.0-18-generic (like Ubuntu 22.04.04), gcc-12 needs to be manually installed. To install gcc-12, execute the following command.

```sh
$ sudo apt-get install gcc-12
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture4.png"
</p>



## 2. Cloning and compiling the SEMA EC

Clone the SEMA source code from the ADLINK GitHub.

```sh
$ git clone https://github.com/ADLINK/sema-linux.git -b sema-ec
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture5.png"
</p>

Go to the cloned source code directory

```sh
$ cd sema-linux
```

Execute the command to compile and install the SEMA EC. You could see some warning messages during the compilation, so omit them.

```sh
$ sudo make
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture6.png"
</p>

Stay in the same directory, and you can install the SEMA EC.

```sh
$ sudo make install
```

<p align="center">
<img src="SEMA EC Installation Guide for Linux.assets/picture7.png"
</p>



## 3. Probing the kernel modules

After installing the SEMA, you need to probe the required kernel modules.

```sh
$ sudo modprobe -a adl-ec adl-ec-boardinfo adl-ec-vm adl-ec-wdt adl-ec-hwmon adl-ec-nvmem adl-ec-bklight adl-ec-i2c adl-ec-gpio adl-ec-nvmem-sec
```



## 4. Installation path

The installation will be on your board in the following path.

| **File**     | **Description**                                           |
| ------------ | --------------------------------------------------------- |
| libsema.so   | EAPI library is located under **/usr/lib/**               |
| semautil     | SEMA command line utility is located  under /**usr/bin/** |
| SEMA modules | SEMA  driver modules are located under **/usr/bin/**      |
