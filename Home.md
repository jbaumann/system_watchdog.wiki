# Welcome to the System_Watchdog Wiki!

[[Installation on the Raspberry Pi]] - installing a daemon on Linux is no problem, but this text describes it anyways.

On this page you can find detailed instructions that you can follow to install the System_Watchdog daemon.

Currently I‘m creating the Wiki. Pages above this line are already filled with information, the ones below are work in progress.

[[Priming the System]] - When you are ready to turn on the main functionality of the ATTiny Daemon read this short text

The Configuration File:
- [[The General Section]] - The General Section contains default values as well as global values used by the System_Watchdog
- The Configuration Types
  - [[Command Type]] - The Command type executes an external command to determine whether the service is healthy
  - [[Network Type]] - The Network type checks whether at least on of the given networks is up
  - [[Connectivity]] - The Connectivity type checks whether a route exists to the given IP address
- Future - Please note, that the functionality to use the following services is already available with the existing
Configuration types, but these might be optimized regarding system overhead.
  - Docker
  - Process

[[Priming the System]]