When you first boot, you'll be in the CLI Shell where you can run certain commands.

# Commands

## Echo
```frosty
echo [any]
```
Prints anything you put after it.

## Shutdown
```frosty
shutdown
```
As the name implies, it sends an ACPI call to shutdown.

## MiniFS
```frosty
minifs
```
For now, its just a visual that'll display "No drives attached".

## Clear
```frosty
clear
```
Clears the console.

## Meminfo
```frosty
meminfo
```
Displays the total memory.

*it is currently bugged and will say 0 MB*

## Desktop
```frosty
desktop
```
Switches from VGA Text mode into 320x200 Regular VGA Mode, gives you a cursor and a minimal desktop environment.

## Induce
```frosty
induce([system.function])
```
Induces the system function you put inside the ().
Currently there is only one programmed function:
```frosty
induce(kernel.panic())
```
which forces a kernel panic by calling `kpanic();`
