Commands can be send to the XMEGA board through the USB virtual com port.
Port settings: 9600 8N1

###Command format
"[command],[parameter1],[parameterN]<cr>"
The command string will be stored in memory, then processed when a carriage return character (0x0D) is received.

###Available Commands
#####Master pulse width

**M**: Set the pulse width of the Master clock, in microseconds  
`Example: "M,1000<cr>" sets Master to 1ms pulse width`

#####Restart
**R**: Restart pulse output with a new period, in microseconds
	Parameters: <period>  
     `Example:         "R,100000<cr>" (restart with 100ms period)`
#####Adjust Tau
**T**: Update tau1-tau3 (time between trigger and leading edge of pulse)
	Parameters: <tau1 in microseconds
				<tau2 ...>
				<tau3 ...>
	
	Example:	tau1 = 1ms (1000us)
				tau2 = 32.5ms (32500us)
				tau3 = 100ms (100000us)

				"T,1000,32500,100000<cr>"
#####Slave clock pulse width
**W**: Update Clock1-Clock3 pulse widths
	Parameters: <Clock1 pulse width in microseconds>
				<Clock2 ...>
				<Clock3 ...>

	Example:	Clock1 = 1ms (1000us)
				Clock2 = 32.5ms (32500us)
				Clock3 = 100ms (100000us)

				"W,1000,32500,100000<cr>"

#####Disable output
**X**: Stop all pulse output immediately  
     `Example: "X<cr>"`