# Overview

This page provide's an overview of **santanamobile** contribution to the AESD Final Project, i will call this project as **BeagleNAS**.

The primary goal of this project is to deploy a simple NAS (Network Attached Storage) using an SanCloud BeagleBone Enhanced with the buildroot. This project aims to enhance skills in embedded software development.

This NAS will support sharing USB Disks (pendrive, external HDD) with the filesystems bellow:

- ext2/ext3/ext4
- fat/vfat
- NTFS

Sharing protocols:

- SMB/CIFS
- NFS
- DLNA

## Project Goal and Motivation

The main goal of this project it's provide a simple, quick and dirty way to deploy a NAS with the Sancloud Beaglebone Enhanced.

## Target Build System

The chosen build system for this project is [Buildroot](https://buildroot.org/). It's a powerful tool that simplifies the process of creating custom Linux systems for embedded devices. It allows for easy configuration and management of packages, making it ideal for developing tailored solutions for the Beaglebone.

## Hardware Platform

I choose the [Sancloud Beaglebone Enhanced WiFi 1G](https://sancloud.com/beaglebone-enhanced-bbe/), is a versatile and robust hardware platform that supports various applications in embedded systems. It features a powerful processor, ample memory, and a range of connectivity options, making it suitable for developing complex projects. Its compatibility with Buildroot further enhances its usability for this project.

Hardware Specs:

| Feature | Details |
|----------|----------|
| Processor | TI AM3358 ARM® Cortex A8 |
| Architecture | 32bit RISC |
| Clock Speed | 1GHz |
| Memory | 1GB DDR3 RAM |
| Storage | 4GB 8-bit eMMC onboard flash storage  + Micro SD |
| GPU | PowerVR SGX530 3D, 20M Polygons/s |
| SIMD Accelerator | NEON floating-point accelerator |
| PRUs | 2 x PRU 32-bit microcontrollers |
| Antenna | Onboard or external via u.FL connector |
| WiFi | 2.4GHz WiFi (1×1) |
| Bluetooth | 2.1/3.0/4.0 |
| Ethernet Port | Gigabit |
| Expansion Port | 2 x 46 Pin |
| Accelerometer & Gyro | MPU-6050 Six-Axis MEMS MotionTracking™ Device |
| Barometer | ST LPS331APTR |
| LCD Video Output | 16-bit via Expansion ports |
| Micro HDMI Video & Audio Output | 1024 x 768, 1280 x 720, 1440 x 900, 1920 x 1080 @24Hz w/EDID Support |
| USB Host Ports | 3 in total (2 x USB 2.0 Type A Host External Ports,  1 Internal USB Host Port) |
| USB Device Port | USB 2.0 Mini OTG External Port |
| Real Time Clock (RTC) | Optional |
| Battery Back Up | Optional CR2032 battery or supercapacitor backed solution for the RTC |
| Power Supply | Mini USB Power Socket or 2.4 DC Jack |
| Temperature Range | 0 to 60°C  temperature range |
| Power Consumption | 210-460mA@5V |
| Dimensions | 86.40 mm × 53.3 mm (3.402 in × 2.098 in) |
| Operating System | Linux, Android, Windows, Cloud9, CE, etc |
| Software Compatibility | Debian, Android, Ubuntu, Cloud9 IDE on Node.js w/ Bonescript library and much more |

![Beaglebone Enhanced](images/sancloud-beaglebone-enhanced.png "Beaglebone Enhanced")

## Diagram

![Diagram](images/diagram.jpg "Diagram")

BTW: actually the board design is for the beaglebone black. I can't found a diagram of Sancloud BeagleBone Enhanced.

## Open Source Projects Used

[Free Bootstrap Admin Template](https://adminlte.io/themes/v3/index3.html) (for web interface)

## Previously Discussed Content

[Setting up Buildroot for Hardware Builds](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)

## New Content

I will use a bootstrap template for web interface (this was the primary goal)

I had some insights in sprint 2, therefore i needed implement some other features to improve security and stability:

- The microsd card corrupted sometimes, so i decide to implement OverlayFS to minimize the problems.
- In order to put a flask application in production mode, i had to implement a reverse proxy in nginx and ad a WSGI server, in this case i used gunicorn.
- I definitely not a frontend guy, i'm struggling with HTML/CSS/JS development, but iḿ learning a lot in the process.

## Shared Material

I will use the skills learned about buildroot.

## Source Code Organization

This project is hosted at:

- Build system [final-project-santanamobile](https://github.com/cu-ecen-aeld/final-project-santanamobile)
- Source files [BeagleNAS](https://github.com/santanamobile/beaglenas)

## Team project members:

- **[santanamobile](https://github.com/santanamobile)**: Scrum Master, Product Owner and Development Team

## Schedule Page

Project schedule can be found [here](https://github.com/cu-ecen-aeld/final-project-santanamobile/wiki/Final-Project-Assignment-Schedule)
