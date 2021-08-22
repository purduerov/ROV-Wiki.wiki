## Table of contents
* [Introduction](#introduction)
* [Framework](#framework)
    * [Structure](#structure)
    * [Data Flow](#data-flow)
* [Creating a Telemetry Component](#creating-a-telemetry-component)
* [Creating a Control Component](#creating-a-control-component)
* [Troubleshooting](#troubleshooting)

## Introduction
The Pilot Interface aims to combine all control and telemetry functions into one software package though that is just the aim. In reality, it's thrown together to work with enough effort, but it does cut down on a lot of work in some aspects.

## Framework
The interface is built on Electron.js, so you will need [Node.js](https://nodejs.dev) installed to run it. It also requires whatever machine is running to have ROS installed as well. So, provided that both Node.js and ROS are installed on the machine, here are the steps to get the software running out of the box:


0. Have ROV up and running and your computer connected to the same network.
    * Also have the gamepad connected
1. Navigate to the `surface` subfolder of the X-- repo.
2. `npm install`
3. `npm run build`
4. `npm start`

You should now be able to control the ROV.

### Structure
* Backend
    * ROS - Communication/Control with ROV
    * Electron.js - Communication with ROS and frontend
* Frontend
    * React.js - Display and control components

The directory layout in `surface`:
* `dist/` - output and asset files (what actually gets run by node.js)
* `electron/` - functions to communicate with ROS nodes (separate for style, so can be moved if needed)
* `ros/` - python scripts to communicate with ROV and back
* `src/` - UI components

#### electron
This folder contains the "watcher" scripts for the Python ROS node files. These functions call the python files as a subprocess, so they're continuously run while the program is alive. They may contain sockets for communicating down to the Python script as ROS is iffy with stdin input, but regular stdout is used for capturing data like telemetry.

#### ros
This folder contains all the Python scripts mentioned above. You can run these completely decoupled from the interface as that acts as a sort of wrapper for these scripts. Some will have socket definitions for the mentioned communications from frontend. It's structured just like the backend ROS folder, so running `catkin_make` and `source devel/setup.bash` is required if you're running the scripts decoupled from the interface.

#### src
This folder is structured by components.

At the root, you'll find the MainWindow .tsx file from which all components are added. You can find all the components in the `components` folder separated by their respective names. So, if you're looking for the Depth component, you'll find it under `src/components/Depth/`.

### Data Flow
The way Electron works is that it splits itself into two processes so neither bogs the other down (though in practice, you can still easily do that). The Main process handles all the backend and data flow stuff like IO while the Renderer process handles all of the component rendering and UI events. IPCMain and IPCRenderer are used for their respective processes to communicate between each other. For example, a button is clicked on UI. The button callback would then use IPCRenderer to communicate with the Main process that would handle any IO or subprocess calls. 
![Data Flow diagram](https://github.com/purduerov/ROV-Wiki/blob/master/Media%20Gallery/DataFlow.png)

## Creating a Telemetry Component
### Creating the UI element
Whatever component you're making, its UI element should always be stored under its own directory like `src/components/MyComponent`.

Create a matching .tsx file (i.e. `src/components/MyComponent/MyComponent.tsx`) and paste in this boilerplate:
```Typescript
import * as React from 'react';
import { ipcRenderer } from 'electron';
import './MyComponent.scss';

const MyComponent: React.FC = () => {
        const [someData, setSomeData] = React.useState(0);        

	ipcRenderer.on('someIPCChannel', (e, data: <dataTypeYoureExpecting>) => {
		//Put data into my whatever
                setSomeData(data);
	});

	return (
		<div className="my-class-name">
			<span>{someData}</span>        
		</div>
	)
}

export default MyComponent;
```

Do note that this example contains an import for a .scss file. It's like a .css file but better.

For the net step, you'll need to integrate your Python ROS script to frontend through the Main process. Create a file under the `electron` and name it according to the ROS node you're calling (i.e. if the node is for gamepad control, name it `gamepadNode.ts` or something like that). Next, paste in this boilerplate into that file:

```Typescript
import path from 'path';
import {spawn} from 'child_process';
import {CHANNEL_NAME} from '../src/components/Log/channels';
import msg, { LOG_ERROR, LOG_WARNING } from '../src/components/Log/LogItem';

const someNode = async (win) => {
    let listener = spawn('python3', ['-u', path.resolve(__dirname, '../ros/path/to/ros/script')]);

    win.webContents.send(CHANNEL_NAME, msg(CHANNEL_NAME, 'Started node'));

    listener.on('exit', code => { 
        win.webContents.send(CHANNEL_NAME, msg(CHANNEL_NAME, 'Node exited', LOG_WARNING));
    });

    listener.stdout.on('data', data => {
        try{
            //An example of parsing an array of values like thruster output
            let arr: Array<number> = JSON.parse(data.toString().split('\n')[0]);
            win.webContents.send('channel_name', arr);
        }catch(e){
            
        } 
    });

    listener.stderr.on('data', data => {
        win.webContents.send(CHANNEL_NAME, msg(CHANNEL_NAME, `Error: ${data}`, LOG_ERROR));
    });

    win.on('close', _ => {
        listener.kill('SIGINT');
    })
}

export default someNode;
```

Note the `CHANNEL_NAME` and its uses are for logging things on frontend and can be completely omitted.

Now simply add the async call to this function in `main.ts`. Follow similar implementations of other function in there as a guide. Also any function calls with an await in front will execute synchronously even if the function definition is async.

## Creating a Control Component
For the most part, the steps are going to be the same as for the Telemetry component except for the addition of UI event capture and sockets for downstream communication in the Main process functions.

Say you have a slider that updates some value on the ROV like thruster power, in the renderer component, you would add:
```Typescript
<Slider
    value = {value}
    callback = {(val) => {
        setValue(val);
        ipcRenderer.send('someChannel', val);
    }}
/>
``` 
Then, you would add a corresponding IPCMain on response in your Main script like so:
```Typescript
    let sock = net.connect(portNumber, undefined, () => {
        win.webContents.send(CHANNEL_NAME, msg(CHANNEL_NAME, 'Socket connected', LOG_SUCCESS));
    });

    ipcMain.on('someChannel', (e, data: number,) => {
        sock.write(`${data}`);
    })

    sock.on('error', _ => win.webContents.send(CHANNEL_NAME, msg(CHANNEL_NAME, 'Socket error!', LOG_ERROR)));

    win.on('close', sock.end);
```
Again, the CHANNEL_NAME related additions are optional and are for logging purposes only.

The final step you would need to do is to add the socket listener in the Python script of whatever ROS node you're working with. I would highly recommend someone rewrite this part, but for the time being, there is a SocketManager class that I made as a stop-gap. Either way, here's what you would add to your Python ROS node script:
```Python
class SocketManager:
    def __init__(self):
        self.running = True
        self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.sock.bind(('127.0.0.1', somePort))
        self.sock.listen(5)
        self.sock.settimeout(1)
        self.connected = False

        self.thread = threading.Thread(target=self.run)
        self.thread.start()

    def shutdown(self):
        self.running = False
        self.sock.close()
        self.thread.join()

    def run(self):
        global SOME_VAR_YOURE_CHANGING

        while not self.connected and self.running:
            try:
                conn, addr = self.sock.accept()
                self.connected = True
            except:
                pass
        while self.running:
            try:
                data = conn.recv(1024)
            except:
                pass
            if data:
                decoded = data.decode()
                SOME_VAR_YOURE_CHANGING = decoded
```

The `SOME_VAR_YOURE_CHANGING` is written like a constant, but like I said, this part was very much stop-gapped into the project, so please fix this up.
## Troubleshooting
### Logger says everything is connected, but the ROV is not responding
Make sure that you're on the same network as the ROV and that the IP being set in setIP.ts file matches where the logic PI is located. Also flick one of the gamepad joysticks to make sure the socket is connected (the node reports to frontend as connected only when it receives that the gamepad has done something)