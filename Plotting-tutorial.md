### Basic plotting in Neptus
Neptus has the capability to plot IMC messages, using the _Real-Time plot_ (found in _Viev_) 
In the [DUNE _Task Interactions_ tutorial](https://github.com/LSTS/dune/wiki/Task-Interactions), we displayed the temperature by printing it to the command line. This way of displaying values is only appropriate for debugging purposes, as it is difficult to follow multiple values, and it is difficult to spot changes and trends. Instead, we will use the plotting capabilities of neptus to display the values. This will also show how you can modify DUNE config parameters from Neptus, in real time.

*	Edit the `prodcon.ini` config file from the _Task Interactions_ tutorial. To interact with Neptus, DUNE needs to run `Transports.Announce` and `Transports.Discovery`. For simplicity, we will pretend that we are a simulated UAV, and add `[Require ../../simulation/uav.ini]` to the start of `prodcon.ini`, since configuration already takes care of Neptus interactions. `prodcon.ini` should now look like this:
```
[Require ../../simulation/uav.ini]

[Tutorials.TempProd/P1]
Enabled = Always
Entity Label = Producer1
Mean value = 37
Standard deviation = 0.5

[Tutorials.TempProd/P2]
Enabled = Always
Entity Label = Producer2
Mean value = 45
Standard deviation = 0.1

[Tutorials.TempCons]
Enabled = Always
Entity Label = Consumer
Target Producer = Producer1

[Transports.Logging]
Enabled = Always
Entity Label = Logger
Transports = Temperature
```
*	Generate configuration file for neptus: Neptus needs to know what parameters are available from a given vehicle, so we need to generate this file and place it in the appropriate folder: `./dune -c development/Tutorials/prodcon -p Simulation -X /path/to/neptus/conf/params`.
*	Run dune: `./dune -c development/Tutorials/prodcon -p Simulation` and open your desired Neptus console.
*	Watch the IMC messages in Neptus: In _View_->_Incomming data_, you should select *x8-00* in the dropdown at the top. Find _Temperature_ in the list on the left. The tabs indicate the different entities that send the _Temperature_ message, so you should see both _Producer1_ and _Producer2_.
*	Display values in real time plot:
    *	Open _View_->_Real-Time plot_, click _Settings_, change the text field to say `temperature: ${Temperature.value}`, and hit the cross.
    *	What happens? The value will jump between the values from the two producers, which is not ideal
    *	Instead, change the _Settings_ text field to 
        ```
        temperature_p1: ${Temperature.Producer1.value}; 
        temperature_p2: ${Temperature.Producer2.value};
        ```
        Ahh, much better: now each of the two producers have their own line in the plot.

**THE FOLLOWING SECTIONs USES THE OLD PLOTTING API, CHECK THE NEW WAY HERE: [[Real-time plot scripts]]**

### Using multiple Real-Time plots
To illustrate a point, we will adjust the temperature from the two tasks, by adjusting 
    *	Open _System configuration_ for the *x8-00*, and check _Access developer parameters_. A list of Tasks, and their corresponding parameters, should appear.
    *	Change _Mean value_ under Producer1 to 0.1 and Temperature under Producer2 to 100. Click _Send_
    *	What happens in the plot? It would be difficult to spot small changes in the temperatures, since the range of the two temperatures differ. 
    * To see the dynamics of both signals, we will move _temperature\_p2_ to its own plot:
        * Open _View_->_Plugin Manager_, select _Real-Time plot_ in the list on the left, and click _Add_. Another _Real-Time plot_ item should appear in the _View_-menu. Move `temperature_p2: ${Temperature.Producer2.value};` to the _Settings_ text field of this new plot.
### Basic math operations
If you want to display the temperature from Producer 2 to be displayed in Fahrenheit instead, you could change the text field to `temperature_p2: ${Temperature.Producer2.value}*1.8 + 32;` This is perhaps more useful when converting radians to degrees: `pitch: ${EstimatedState.theta}*180/Math.PI`. Other basic math operations are also available, e.g. Math.sin. The Real-Time plot plot specification text field is simply JavaScript, which has [many built-in math functions](https://www.w3schools.com/jsref/jsref_obj_math.asp). The fact that it is JS can also [cause some problems](https://github.com/LSTS/neptus/issues/80).