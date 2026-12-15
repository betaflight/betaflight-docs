# Hardware Debugging In Eclipse

Build a binary with debugging information using command line or via Eclipse make target.

Example Eclipse make target

![Eclipse make target for the OLIMEXINO GDB build](../assets/eclipse-gdb-debugging/make%201%20-%20OLIMEXINO%20GDB.PNG)

# GDB and OpenOCD

start openocd

Create a new debug configuration in eclipse :
![connect to openocd](http://i.imgur.com/somJLnq.png)
![use workspace default](http://i.imgur.com/LTtioaF.png)

you can control openocd with a telnet connection:

```
telnet localhost 4444
```

stop the board, flash the firmware, restart:

```
	reset halt
	wait_halt
	sleep 100
	poll
	flash probe 0
	flash write_image erase /home/user/git/betaflight/obj/betaflight_STM32F4DISCOVERY.hex 0x08000000
	sleep 200
	soft_reset_halt
	wait_halt
	poll
	reset halt
```

A this point you can launch the debug in Eclipse.
![Eclipse debug view during a session](http://i.imgur.com/u7wDgxv.png)

# GDB and J Link

Here are some screenshots showing Hydra's configuration of Eclipse (Kepler)

If you use cygwin to build the binaries then be sure to have configured your common `Source Lookup Path`, `Path Mappings` first, like this:

![Source lookup path and path mappings for cygwin](../assets/eclipse-gdb-debugging/config%207.PNG)

Create a new `GDB Hardware Debugging` launch configuration from the `Run` menu

It's important to have build the executable compiled with GDB debugging information first.
Select the appropriate .elf file (not hex file) - In these examples the target platform is an OLIMEXINO.

DISABLE auto-build

![Project properties with automatic build turned off](../assets/eclipse-gdb-debugging/config%201.PNG)

Choose the appropriate gdb executable - ideally from the same toolchain that you use to build the executable.

![Debug configuration, Main tab](../assets/eclipse-gdb-debugging/config%202.PNG)

Configure Startup as follows

Initialization commands

```
target remote localhost:2331
monitor interface SWD
monitor speed 2000
monitor flash device = STM32F103RB
monitor flash download = 1
monitor flash breakpoints = 1
monitor endian little
monitor reset
```

![Debug configuration, Debugger tab](../assets/eclipse-gdb-debugging/config%203.PNG)

![Debug configuration, Startup tab](../assets/eclipse-gdb-debugging/config%204.PNG)

It may be useful to specify run commands too:

```
monitor reg r13 = (0x00000000)
monitor reg pc = (0x00000004)
continue
```

![Debug configuration, Startup tab continued](../assets/eclipse-gdb-debugging/config%2013.PNG)

If you use cygwin an additional entry should be shown on the Source tab (not present in this screenshot)

![Debug configuration, Source tab](../assets/eclipse-gdb-debugging/config%205.PNG)

Nothing to change from the defaults on the Common tab

![Debug configuration, Common tab](../assets/eclipse-gdb-debugging/config%206.PNG)

Start up the J-Link server in USB mode

![J-Link server in USB mode](../assets/eclipse-gdb-debugging/config%209.PNG)

If it connects to your target device it should look like this

![J-Link server connected to the target](../assets/eclipse-gdb-debugging/config%2010.PNG)

From Eclipse launch the application using the Run/Debug Configurations..., Eclipse should upload the compiled file to the target device which looks like this

![Eclipse uploading the firmware to the target](../assets/eclipse-gdb-debugging/config%2011.PNG)

When it's running the J-Link server should look like this.

![J-Link server while the firmware runs](../assets/eclipse-gdb-debugging/config%2012.PNG)

Then finally you can use Eclipse debug features to inspect variables, memory, stacktrace, set breakpoints, step over code, etc.

![Eclipse debugging with variables, memory and breakpoints](../assets/eclipse-gdb-debugging/debugging.PNG)

If Eclipse can't find your breakpoints and they are ignored then check your path mappings (if using cygwin) or use the other debugging launcher as follows. Note the 'Select other...' at the bottom of the configuration window.

![Alternative debug launcher for when breakpoints are ignored](../assets/eclipse-gdb-debugging/config%208%20-%20If%20breakpoints%20do%20not%20work.PNG)
