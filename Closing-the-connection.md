# How can I disconnect from the DMXServer?
This is actually very straight forward, just use .close()
```py
dmxClient.close(verbose=False)
```
The 'verbose' argument controlls the verbose output of the function.  
Keep in mind that this will not cause the DMXServer to stop if it was started with the '-s' parameter