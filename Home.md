# NumValue+
## Sending Data to the Module.
Send in table formats like this:
```lua
local Points = {
	Name = "Points",
	DefaultValue = 0,
        MaxValue = 1000000000 -- 1 Billion
}
```
Then it will receive the input and run this:
```lua
local datacollected={[1]="create NumberValue: Points",[2]="set NumberValue: DefaultValue",[3]="max NumberValue: MaxValue"}
```
It will run through a process called RunTask, while RunCmd is giving RunTask the commands.
```lua
framework.runtask(cmdinfo1[1],plr)
framework.runtask(cmdinfo1[2],plr)
framework.runtask(cmdinfo1[3],plr)
```
Heres a test I did:<br>
![image](https://user-images.githubusercontent.com/122659172/235332496-bb2ce01d-6a18-4142-80e4-27ad3ccf0527.png)
## Saving Data with the Module.
Get your datastore table ready.
```lua
local DB = {
        Name = "MyDS",
        Key = "MyKey"
}
```
W.I.P.