In pre-release 0.8 I have added the capability to **send commands** to the RPI.

For now, commands do nothing but print the parameter received.

For each car, a topic with name **carcommans/carid** is used.
To send commands to the CAR simply send a well formatted JSON msg to this topic

This is an example of command:

`{"CARID":"BMWX1", "SENDER":"TEST",`
`"DTIME":"01-01-2018 18:15:26","COMM_TYPE":"PRINT",`
`"PARAMS":[1,"pippo"]}`

Commands Processor is implemented as a System Service.
Command are logged in OBD2_HOME/commands.log
