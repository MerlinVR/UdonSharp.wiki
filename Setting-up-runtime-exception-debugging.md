You will often find yourself with programs that can only be debugged in-game. In order to catch these errors and make them easier to understand, U# includes a runtime exception watcher that will look for exceptions from VRChat's output log. The watcher will then output the script and line that threw that exception to your editor's log.

### Setup instructions
#### Editor setup
1. In your editor open the project settings menu 

<img src="https://i.imgur.com/p0GUWt4.png" width="15%" height="15%" />

2. Enable `Listen for client exceptions` in the Udon Sharp settings 

<img src="https://i.imgur.com/twiUcpa.png" width="30%" height="30%" /> 

#### VRChat client setup
1. Right-click on VRChat in your Steam library and click `Properties...`

<img src="https://i.imgur.com/svZWb1J.png" width="30%" height="30%"/> 

2. Click `Set Launch Options...`

<img src="https://i.imgur.com/Nb9aEPc.png" width="30%" height="30%"/> 

3. Add the launch argument `--enable-udon-debug-logging` to the launch options and click OK

<img src="https://i.imgur.com/VxLJOUM.png" width="30%" height="30%"/> 


***

Now once you have the client and editor setup, you just need to start your game and load into the world. Any errors that are thrown in your world will be output to your editor's console. This is an example of what the error will look like, you probably won't be getting the same error and it won't be in the same code file.

<img src="https://i.imgur.com/MIMfWhH.png" width="100%" height="100%"/> 