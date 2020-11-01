1. Add thread child script to any object in a scene
- Open your bubbleRob scene
- Click on any of the cylinders you used as obstacles 
- Click on `Add → Associated Child Script → Threaded Script` 
- Open the script by double clicking on the `file icon` next to the cylinder 
- Find the function `sysCall_threadmain()` 
- Write the following as the only line in that method <br>
 `simExtRemoteApiStart(19999)`

2. Disable BubbleRob script 
- Open the `Tools/ scripts` window
- Select the `script` on `bubbleRob` 
- Click on `Disable` 
- Close the scripts window. You will see an `x` next to the script for bubbleRob.



