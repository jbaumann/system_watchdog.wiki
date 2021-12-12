# Welcome to the System_Watchdog Wiki!

On this page you can find detailed instructions that you can follow to install the System_Watchdog daemon.

[[Installation on the Raspberry Pi]] - installing a daemon on Linux is no problem, but this text describes it anyways.

[[Priming the System]] - When you are ready to turn on the functionality of the System_Watchdog read this short text

Currently I‘m creating the Wiki. Pages above this line are already filled with information, the ones below are work in progress.

[[Walkthrough: Installing the System_Watchdog in 10 easy steps]]

The Configuration File:
- [[The [General] Section]] - The General Section contains default values as well as global values used by the System_Watchdog
- The Configuration Types
  - [[Command Type]] - The Command type executes an external command to determine whether the service is healthy
  - [[Network Type]] - The Network type checks whether at least on of the given networks is up
  - [[Connectivity]] - The Connectivity type checks whether a route exists to the given IP address
# Possible Future Functionality
Please note, that the functionality to use the following services is already available with the existing
Configuration types, but these might be optimized regarding system overhead.
  - Docker
  - Process