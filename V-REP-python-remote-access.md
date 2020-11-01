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

3. Write a  Python code :  `bubbleRob_control_synchronous.py`


4 Copy necessary files : 
- Create a working directory (myFolder)
- Navigate to your V-REP installation folder
- Navigate into the `programming/remoteApiBindings/python/python`
- Copy all the .py files into your working folder
- Navigate `programming/remoteApiBindings/lib/lib/Windows/64Bit`
- Copy `remoteApi.dll` file to your working directory

5 Open `bubbleRob` scene on `VREP` and RUN

6 Open terminal on Windows and type `$ python  bubbleRob_control_synchronous.py` on your terminal and run.


```python
# bubbleRob_control_synchronous.py
#Import Libraries:
import vrep                #V-rep library
import sys
import time                #used to keep track of time
import numpy as np         #array library

#Pre-Allocation
vrep.simxFinish(-1) # just in case, close all opened connections

#Connect to V-rep server
clientID=vrep.simxStart('127.0.0.1',19999,True,True,5000,5)

if clientID!=-1:  #check if client connection successful
    print ('Connected to remote API server')
else:
    print ('Connection not successful')
    sys.exit('Could not connect')

#Start simulation with a synchronous mode
vrep.simxSynchronous(clientID,True) # Enable the synchronous mode (Blocking function call)
# Simulation starts and the first simulation step waits for a trigger before being executed
vrep.simxStartSimulation(clientID, vrep.simx_opmode_oneshot)

#Retrieve motor handles
errorCodeL,left_motor_handle=vrep.simxGetObjectHandle(clientID, \
                                'leftMotor',vrep.simx_opmode_oneshot_wait)
errorCodeR,right_motor_handle=vrep.simxGetObjectHandle(clientID, \
                                 'rightMotor',vrep.simx_opmode_oneshot_wait)
# Retrieve sensor handle
errorCodeS,sensor_handle=vrep.simxGetObjectHandle(clientID, \
                                 'sensingNose',vrep.simx_opmode_oneshot_wait)
# Request Proximity sensor values in Streaming mode
errorCodeR,detectionState,detectedPoint,detectedObjectHandle,detectedSurfaceNormalVector= \
                    vrep.simxReadProximitySensor(clientID,sensor_handle,vrep.simx_opmode_streaming)

#Set initial simulation properties
wheelVelocityLeft=wheelVelocityRight = 1    # initial wheel veloicties
simulationStartTime = time.time()           # simulation start time
simulationTime = 30                         # simulation time

# simulation loop
while (time.time() - simulationStartTime) < simulationTime:
    #Loop Execution
    # Trigger simulation and simulation begins in a synchronous manner
    vrep.simxSynchronousTrigger(clientID);
    # After this call(simxGetPingTime), the first simulation step is finished (Blocking function call)
    # Now we can safely read all streamed values
    vrep.simxGetPingTime(clientID)
    # Read sensor measurements from buffer
    errorCode,detectionState,detectedPoint,detectedObjectHandle,detectedSurfaceNormalVector= \
    vrep.simxReadProximitySensor(clientID,sensor_handle,vrep.simx_opmode_buffer)
    # average measurements
    sensor_val = np.linalg.norm(detectedPoint)


    # Calculate control action
    # if obstacle is detected, then turn.
    if sensor_val < 0.4 :
        wheelVelocityRight =   2
        wheelVelocityLeft =    -2
    else:
        wheelVelocityLeft = wheelVelocityRight = 1

    # Set Joint Veolocities
    # communication to V-rep is temporalally on a pause to send multiple joint
    # velocities simultaneously
    vrep.simxPauseCommunication(clientID,1); #pause communication
    # Set left-joint velocity
    errorCode=vrep.simxSetJointTargetVelocity(clientID,left_motor_handle, \
                                         wheelVelocityLeft, vrep.simx_opmode_oneshot)
    # Set right-joint velocity
    errorCode=vrep.simxSetJointTargetVelocity(clientID,right_motor_handle, \
                                         wheelVelocityRight, vrep.simx_opmode_oneshot)
    vrep.simxPauseCommunication(clientID,0); #resume communication

    # Display simulation result
    elapsedTime = time.time()-simulationStartTime #elaped time since start of simulation
    #print 'simTime:{0:2.1f}, sensorValue:{1:2.1f}'.format(elapsedTime, sensor_val)
    print ('simTime:{0:2.1f}, sensorValue:{1:2.1f}'.format(elapsedTime, sensor_val))
    print ('wheelVelocityLeft:{0:2.1f}, wheelVelocityRight:{1:2.1f}' \
                              .format(wheelVelocityLeft, wheelVelocityRight))

#############################
#Post ALlocation- stop robot#
#############################
# Set left-joint velocity to zero
errorCode=vrep.simxSetJointTargetVelocity(clientID,left_motor_handle,0, vrep.simx_opmode_oneshot)
# Set right-joint velocity to zero
errorCode=vrep.simxSetJointTargetVelocity(clientID,right_motor_handle,0, vrep.simx_opmode_oneshot)
# Stop simulation
vrep.simxStopSimulation(clientID, vrep.simx_opmode_oneshot)
# Before closing the connection to V-REP, make sure that the last command sent out had time to arrive. You can guarantee this with (for example):
vrep.simxGetPingTime(clientID)
# Now close the connection to V-REP:
vrep.simxFinish(clientID)
print ('{0}'.format("control complete and connection lost ..."))
```

