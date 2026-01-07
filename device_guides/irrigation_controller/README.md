# Irrigation Controller

The Irrigation Controller is responsible for controlling pumps, valves,
and irrigation schedules based on commands from the FMS system.

It acts as the primary actuator between software decisions and physical water flow.

## Typical Responsibilities
- Turning pumps ON and OFF
- Opening and closing irrigation valves
- Enforcing safety limits during operation
- Reporting operational status back to the system

This guide explains how the controller behaves during normal use
and how to safely interact with it.
