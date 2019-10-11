For each of the features below, two versions need to be developed:<br>
1. Connection-based feature: The window here is X number of connections preceding the current netflow<br>
2. Time-based features: The window here is X minutes (or seconds) preceding the current netflow timestamp .<br>
 
“In the window” means within the range of the connection-based or time-based rolling window.<br>
 
`"Total XXX Packets"`
- Total flows in the forward direction in the window
- Total flows in the backward direction in the window

`"Total Length of XXX Packets"`
- Total size of netflows in forward direction in the window
- Total size of netflows in backward direction in the window

`"XXX Packet Length Max"`
- Minimum size of flow in forward direction in the window
- Maximum size of flow in forward direction in the window

`"XXX Packet Length Min"`
- Minimum size of flow in backward direction in the window
- Maximum size of flow in backward direction in the window

`"XXX Packet Length Mean"`
- Mean size of flow in forward direction in the window
- Mean size of flow in backward direction in the window

`"XXX Packet Length Std"`
- Standard Deviation size of flow in forward direction in the window
- Standard Deviation size of flow in backward direction in the window

`"???"`
- Time between 2 flows in the window in the forward direction
- Time between 2 flows in the window in the backward direction

`"XXX Header Length"`
- Total bytes used in headers in the forward direction in the window
- Total bytes used in headers in the backward direction in the window

`"Fwd XXX Flags"`
- Number of times a PSH flag was set in flows in the window in the forward direction
- Number of times a URG flag was set in flows in the window in the forward direction

`"Bwd XXX Flags"`
- Number of times a PSH flag was set in flows in the window in the backward direction
- Number of times a URG flag was set in flows in the window in the backward direction

`"XXX Flag Count"`
- Number of flows in the window with FIN flag
- Number of flows in the window with SYN flag
- Number of flows in the window with RST flag
- Number of flows in the window with PUSH flag
- Number of flows in the window with ACK flag
- Number of flows in the window with URG flag
- Number of flows in the window with CWE flag
- Number of flows in the window with ECE flag
