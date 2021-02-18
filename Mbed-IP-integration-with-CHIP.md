# Brief
This page describes the possibilities of integrating Mbed IP with the CHIP project.

Both Mbed platform and CHIP project have common features that define IP communication. However, the approach to architecture is slightly different 
which means a challenge in their integration.

[Mbed and CHIP IP comparison](https://confluence.arm.com/display/BSGSoftware/Mbed+IP+integration+with+CHIP)

# Integration approach

Following Zephyr approach, a BSD socket adaptation layer will be provided on top of the existing Mbed Socket API. 
This adaptation layer should be more resilient to change compared to conditionally compiled code. 
When complete, it can be upstreamed to mbed-os and benefit all users of the ecosystem.   

Some part of the system like interface will require conditional code but are rather small.
