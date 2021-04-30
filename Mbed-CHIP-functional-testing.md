# Brief

This page describes the CHIP project's functional testing approach for Mbed applications. It allows you to better understand the use of tools and frameworks for device validation.

# Functional testing approach

According to the CHIP project design idea:

_"The ability to run tests on actual and emulated hardware is paramount in embedded projects. CHIP is no exception. We want on-device testing to be a first class goal of CHIP architecture. On-device testing requirements apply both to Continuous Integration testing for main CHIP software stack development and to eventual CHIP product certification."_

However, functional testing requires a host machine to run and control the testing program. Connection and data exchange between the host machine and the device under test is necessary. Various communication interfaces and protocols are used for this purpose (i.e serial port, network communication via Ethernet, or WiFi).

The common functional test scenario involves the following steps:

* Get binaries image of testing application (build directly or download CI artifacts)
* Flash binary image to the device under test
* Configuration functional tests
* Run testing
* Collecting and processing the results

CHIP Mbed functional Testing happens at system level on real hardware. The host machine running the tests should be connected to the board under test via serial port. The tests send a succession of commands to the connected boards or trigger external tools action that changes the device state and asserts the results reported by the hardware.

For example, here is a test validating that WiFi connection works:

**Preparation:** The device is connected to the host via serial port and executes the shell example application.

**The test:**

1. Checking if the device is connected
1. Sending the command connecting with network credentials
1. Check device response
1. Check the device IP address
1. Checking if there is a new device connected to the host network

The Mbed CHIP functional tests are coded in Python and use the pyTest framework. This also allows for easy integration with external CHIP tools such as device-controller. 

# Requirements

# Build applications

# Flash binaries to device

# Functional tests

## Configuration

## Running the tests

## Tests results