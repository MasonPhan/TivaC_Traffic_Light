TivaC Traffic Light Controller

Demo: https://youtu.be/5MOh0iEnEak

This project was a college assignment using a TivaC microcontroller to design a small scale traffic light system.
The purpose was to show time delays using the Systick timer in C
This also showed real time synchronization by designing a finite state machine controller.

The finite state machine uses 9 different states goS,waitS,goW,waitW,ped4,ped5,ped6,ped7,ped8.
In the Traffic Light & Pedestrian Controller, the SysTick timer provides repeatable 10 ms time ticks so each Moore FSM state stays active.
SysTick is a built-in 24-bit down-counting timer inside ARM Cortex-M cores that decrements once per clock tick until reaching zero, sets its COUNT status flag, 
and automatically reloads from the reload register.


This project consist of an intersection with traffic lights and a crosswalk.
There are 3 buttons (south, west, and pedestrians) and 8 output lights for the traffic lights and crosswalk lights.
