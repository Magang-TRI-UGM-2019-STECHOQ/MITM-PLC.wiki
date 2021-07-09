MITM PLC

# Main Project

## Common configuration
```
	+-----------+           +-----------+
	|    PLC    | <-------- |    PC     |
	|           | --------> | (CODESYS) |
	+-----------+           +-----------+

	PLC directly connected to PC, which a compiler had been installed
```

## Trial configuration
```
	+-----------+           +-----------+           +-----------+
	|    PLC    | <-------- |  Capture  | <-------- |    PC     |
	|           | --------> |  Device   | --------> | (CODESYS) |
	+-----------+           +-----------+           +-----------+

	- Capture device forwards packet from PC->PLC or PLC->PC
```


## Desired Result
### Capture data from PLC
```
	+-----------+           +-----------+
	|  Capture  | <-------- |    PC     |
	|  Device   | --------> | (CODESYS) |
	+-----------+           +-----------+

	- Capturing binary sent from PC and save it as file
	- Capture device can be recognized as PLC if PC scans the network
```

### Download compiled binary to PLC from Remote PC
```
	+-----------+           +-----------+
	|    PLC    | <-------- |   Remote  |
	|           | --------> |     PC    |
	+-----------+           +-----------+

	captured binary file is saved in Remote PC
```


#### Notes
	- CODESYS : IDE & PLC Code compiler