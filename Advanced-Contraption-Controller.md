# Gadgets & Gizmos Advanced Contraption Controller Wiki

The `Advanced Contraption Controller` is a programmable node graph editor allowing for complex logic and control using a blueprint style interface.

![Blank Graph](images/blank.png)

## Contents

- [Getting Started](#getting-started)
- [Nodes](#nodes)
- [Port Types](#port-types)
- [Wiring](#wiring)
- [Best Practices](#best-practices)
- [Inputs and Outputs](#inputs-and-outputs)
- [Named Events](#named-events)
- [Functions](#functions)
- [Function Plotter](#function-plotter)
- [Graph sharing](#graph-sharing)
- [FAQ](#faq)

## Getting Started

Place down an `Advanced Contraption Controller` and use `Sneak + Use` to open the `Node Graph` GUI.

You can select one of the `Templates` or a `Blank` graph to get started.

Assuming you selected `Blank` the general layout of the GUI is:
- Left hand sidebar: Node browser.
- Center Graph: Graph workspace.
- Right hand sidebar: Node configuration, variable selection, and block target selection.

Holding `Shift` while hovering over a node in the `Node Browser` sidebar will show a summary explanation of what that node does.


## Nodes

<details>
<summary><strong>Event Nodes</strong></summary>

| Node | Inputs | Outputs | Description |
| --- | --- | --- | --- |
| On Update | — | Execution | Pulses once every game tick. |
| Periodic Pulse | Interval | Execution | Pulses at a configurable interval. |
| On Value Changed | Value | Execution, Value | Pulses when the supplied value changes. |
| Delta Time | - | Value | Returns delta time. |
| On Channel Change | Key | Execution, Value | Pulses when the channel changes. |
| On Graph Ready | - | Execution | Pulses when the node graph has finished loading and is ready to run. |
| On Named Controller Event | Event | Execution, Data | Pulses a `Send Named Controller Event` node is pulsed. |
| Send Named Controller Event | Execution, Data, Distance | Execution | Pulses `On Named Controller Event` nodes with the same `Event` name and transmits data. |
| On Physical Interaction | - | Execution, (Event Data) | Pulses when a player interacts with the controller. |
| On Redstone Change | - | - | NYI. |
| On Variable Change | - | Execution, Value | Pulses when the supplied variable changes. |

</details>

<details>
<summary><strong>Sensor and I/O Nodes</strong></summary>

| Node | Inputs | Outputs | Description |
| --- | --- | --- | --- |
| Configured Key Input | Key | Execution, Active, Value | Pulses when the configured Key is pressed. |
| Direct Target Output | Target | Execution, Value | Sends a Quantized redstone signal strength to the target block. |
| Discovered Target Input | Target | Execution, Value | Pulses when recieving a redstone signal from the target. |
| Gamepad Input | Key | Execution, Active, Value | Pulses and returns an analogue value from a gamepad event. |
| Goggles Tracker | - | Multiple | Returns information about the wearer and location of the paired `Smart Glasses`. |
| Linker Face Input | Target, Face | Execution, Active, Value  | Pulses when recieving a redstone signal from the target face. |
| Linker Face Output | Target, Face | Value | Outputs a redstone signal strength to the target face. |
| Local Redstone Input | - | - | NYI. |
| Local Redstone Output | - | - | NYI. |
| Mouse Input | MouseInput, Reset Axis, Timeout | Execution, Active, Value | Allows mouse control to be used with the Advanced Contraption Controller. |
| Play Sound | Loop, Pitch, Sound, Volume, World, XYZ | - | Plays a sound. |
| Redstone Link Input | Frequency | Execution, Active, Value | Pulses when reciving a redstone signal strength on the set frequency. |
| Redstone Link Output | Frequency, Value | - | Outputs a redstone signal strength on the set frequency. |
| Reset Outputs | - | - | NYI. |


</details>

<details>
<summary><strong>Flow and Logic Nodes</strong></summary>

| Node | Inputs | Outputs | Description |
| --- | --- | --- | --- |
| And | A, B | Boolean | Outputs `TRUE` if both inputs are `TRUE`. |
| Branch | Execution, Boolean | Execution (TRUE), Execution (FALSE) | Logical `IF`  statement, pulses `TRUE` or `FALSE` when pulsed based on `Boolean`. |
| Compare | A, B, Operator | Boolean | Compares both inputs using an operator and outputs `TRUE` or `FALSE`. |
| Edge Detector | Boolean | Falling (Boolean), Rising (Boolean) | NYI. |
| Flip-Flop | Execution | Boolean | Alternates between `TRUE` and `FALSE` when pulsed. |
| Gate | Execution | Execution, Open (Boolean) | Allows `Execution` to flow through only when `Open` is `TRUE`. |
| Latch | - | - | NYI. |
| Not | Boolean | Boolean | Inverts a Boolean. |
| Or | A, B | Boolean | Outputs `TRUE` when either input is `TRUE`. |
| Pulse On Change | Value | Execution | Pulses when `Value` changes. |
| Select Data | Condition (Boolean), True (datatype any), False (datatype any) | Value | Outputs either `True` or `False` input value depending on the Boolean condition. |
| Switch | Type, Selector | Execution or Data | Selects the zero-based execution output in `Exection` mode, or returns the selected `Data` case in `Data` mode; Falls back to `Default`. |


</details>

<details>
<summary><strong>Math Nodes</strong></summary>

| Node | Inputs | Outputs | Description |
| --- | --- | --- | --- |
| -x | Value | Value | Inverts a number between posive and negative. |
| Acos | Number | Value | Outputs the arccosine of a number in radians. |
| ASin | Number | Value | Outputs the arcsine of a number in radians. |
| Absolute | Number | Value | Returns the number without a negative sine. |
| Add | A, B | Value | Adds both numbers together. |
| Atan | Number | Value | Outputs the arctangent of a number in radians. |
| Atan2 | X, Y | Value | Outputs the arctangent of Y divided by X in radians, using the correct quadrant. |
| Average | A, B | Value | Outputs the average of both numbers. |
| Ceil | Number | Value | Rounds a number up to the nearest whole number. |
| Clamp | Min, Max, Value | Value | Keeps a number between the chosen minimum and maximum. |
| Cos | Value | Value | Returns the cosine of a number. |
| Curve | Value, Min, Max, Speed | Value | Maps a clamped value through a drawn curve. |
| Divide | A, B | Value | Divides A by B. |
| Euler to Quaternion | Euler (map) | Quaternion (map) | Converts ZXZ Euler angles in radians to Quaternion. |
| Euler to Tait Bryan | Euler (map) | Tait-Bryan (map) | Converts ZXZ Euler angles to XYZ Tait Bryan angles, using radians. |
| Exp | Number | Value | Outputs e raised to the power of a number. |
| Floor | Value | Value | Rounds a number down to the nearest whole number. |
| LN | Number | Value | Returns the natural logarithm of a number. |
| Log | Base, In | Value | Returns the logarithm of a number using the selected base. |
| Lerp | A, B, Amount | Value | Blends between 2 numbers by the chosen amount. |
| Map Range | In Min, In Max, Out Min, Out Max, Value | Value | Converts a number from one range to another. |
| Max | A, B | Value | Outputs the larger of both numbers. |
| Min | A, B | Value | Outputs the smaller of both numbers. |
| Modulo | A, B | Value | Outputs the remainder after dividing A by B. |
| Moving Average | In, Samples | Average | Averages the most recent values to smooth a noisy number. |
| Multiply | A, B | Value | Multiplies both numbers together. |
| Peak | In | Max, Min | NYI. |
| Power | Base, Exp | Result | Raises the base number to an exponent. |
| Quaternion to Euler | Quaternion (map) | Euler (map) | Converts Quaternion into ZXZ Euler angles, using radians. |
| Quaternion to Tait Bryan | Quaternion (map) | Tait Bryan (Map) | Converts Quaternion into XYZ Tait Bryan angles, using radians. |
| Random Float | - | Value | Returns a random float value between 0.0 and 1.0. |
| Random Float In Range | Min, Max | Value | Returns a random float value within the min/max range. |
| Random Int | Max | Value | Returns a random whole number. |
| Random Int In Range | Min, Max | Value | Returns a random whole number within the min/max range. |
| Round | Value | Value | Rounds a number to the nearest whole number. |
| SQRT | In | Out | Returns the square root of a number. |
| Sin | Value | Value | Returns the Sine of a number. |
| Subtract | A, B | Value | Subtract B from A. |
| Tait Bryan to Euler | Tait Bryan (map) | Euler (map) | Converts XYZ Tait angles to ZXZ Euler angles using radians. |
| Tait Bryan to Quaternion | Tait Bryan (map) | Quaternion (map) | Converts XYZ Tait angles in radians to Quaternion. |
| Tan | In | Out | Outputs the tangent of an angle in radians. |
| Value Delta | In | Delta | Outputs the values delta change since the previous graph tick. |
| Vector Add | A (map), B (map) | Value (map) | Adds both vectors together. |
| Vector Difference | A (map), B (map) | Value (map) | Returns the absolute difference between both vectors on every axis. |
| Vector Distance | A (map), B (map) | Value (map) | Returns the distance between both vectors. |
| Vector Magnitude | A (map) | Value (number) | Returns the length of the vector. |
| Vector Invert | A (map), B (map) | Value (map) | Negates every value in the vector. |
| Vector Multiply | A (map), B (map) | Value (map) | Multiplies the X,Y,Z values of both vectors together. |
| Vector Subtract | A (map), B (map) | Value (map) | Subtracts Vector B from Vector A. |


</details>

## Port Types

Port types refer to the ports `Data Type` and are:
- String: A string.
- Number: A number, can be a float, double, or integer value.
- Map: A collection of named key,value pairs, parsed as a JSON object.
- List: A collection of values, parsed as a table or array.
- Boolean: A Boolean value.
- Target: Always unwired, used in some nodes to specify a target block to read from or write to, like the `Get Data` and `Set Data` nodes.
- Any: Type agnostic, accepts any data type.

Ports are color coded and type checked, non-matching types are rejected making it impossible to accidentally incorrectly wire them up.
If you need to convert a string to a number or any other type conversion use the `Convert Type` node and specify the output data type.

## Wiring

Wiring up nodes is simple, drag a wire from one of the ports and release it on top of the port you want to wire it into, you can release it into empty space on the node graph to open the wiring node browser context menu.

Wires are type checked and color coded, so only matching ports can be wired together.

Some nodes have a `White Diamond` in their title bar, this is the `Execution Port`, those ports need to be `Pulsed` in order for that node to work, nodes without the `Execution` port are called `Passive` nodes and function on their own.

Examples of `Execution` nodes are:
- Set Variable: When pulsed updates the variable with the new value.
- Set Data: When pulsed updates the target block with the new properties.

![Wiring Example](images/wired.png)

## Best Practices

The `On Update` node should be used sparingly, ideally not at all, instead if possible opt for using one of the other pulsing nodes like:
- Periodic Pulse
- On Value Changed
- Input Nodes
- Event Nodes

`On Update` runs every tick which can be very expensive on large `Node Graphs`.

When using inputs, you primarily want to use the `Configured [type] Input` nodes or `Linker Face Input`. The `Advanced Contraption Controller` is also able to read and send redstone signal from its sides.

For the best control experience use the `Contraption Network Linker` to wirelessly bind blocks and block faces to the `Advanced Contraption Controller` eliminating the need for `Redstone Links`.

`Direct Target Output`, and `Linker Face Output` are functionally similar nodes, where `Linker Face Output` outputs a redstone signal strength (0-15), and `Direct Target Output` outputs a quantized redstone signal strength (0.0 - 1.0). For complete control of the target block use the `Set Data` node to directly set values and properties of the block.

`Get Data` and `Set Data` are powerful nodes and can be used in any graph instead of any other block input/output nodes.

![Data Nodes](images/nodes.png)

Double clicking on a wire will add in a `Re-Route` node for better wire aesthetics.

The `Named Event` nodes can be used in the same graph to transmit execution pulses and data cleanly across large graphs without long messy wires.

Sticky notes should be used to annotate what node clusters do and comment groups should be used for visual clarity and readability of the graph.


![Sticky Notes](images/sticky.png)
![Comment Groups](images/comment.png)
![Smart Glasses](images/goggles.png)
![Contraption Network Linker](images/linker.png)

## Inputs and Outputs

## Named Events

Named events are a pair of nodes that allow wireless communication across `Advanced Contraption Controllers` and `CC:Tweaked`.

To use them simply set up a `Send Named Event` node with a name and the data, then in any other `Advanced Contraption Controller` set up the `On Named Event` node with the same name, it will pulse its `Execution` wire when it receives an event.

Named events can also be used with the [CC:Tweaked Bridge](https://github.com/Riieno/Gadgets-And-Gizmos/wiki/CC:Tweaked-Bridge) over `Rednet` using `Wireless Modems` by setting the `Named Event Name` as the Rednet Channel to send and recieve between the `Advanced Contraption Controller` and the `CC:Tweaked Computer`.


![Named Events](images/events.png)(named-events)

## Functions

Functions are a term used for node groups, to create a function, select multiple nodes on a graph and right click on one then select `Convert to function`. This will move those nodes into a `Sub-Graph`.
You can also do this by right clicking on a `Comment Group` and selecting `Convert to function`.
![Function Example 1](images/function.png)
![Function Example 2](images/function_2.png)

## Function Plotter

The Function plotter is a 2D Math notation function plotter, allowing you to plan out complex math formulas and convert them into `Graph Functions` to be used inside the node graph.

![Function Plotter](images/plotter.png)

## Graph Sharing

To share a graph, click on the `Share` button in the tool bar and give it a name. You have 2 options for sharing.
- Local: saves the graph locally to the /shared_graphs directory as a JSON file to be sent to friends.
- Share Link: Saves the graph on the https://gg-mc.com server to be shared over the internet via share link.

![Graph Sharing](images/share.png)

## FAQ

Where are shared graphs saved?
- In the minecraft /shared_graphs directory on the server or client, you can choose when saving a graph

When I create a share link what happens?
- When you create a share link, your current saved graph is parsed into a JSON format, serialized and sanitized then uploaded to https:gg-mc.com with a UUID for it, you can then copy and paste that link to send it to a friend. Opening the link will load a web based node graph that doesn't function but will show the layout and wiring of the saved graph and allow downloading the graph or installing it directly into the minecraft instance

How do I use the `HUD` nodes?
- First open the `Linker` GUI and place a `Smart Glasses` item in the `Goggles` slot, it will bind them to that `Advanced Contraption Controller`, from there you just need to wear them to get access to the `Goggles Tracker` and `HUD` nodes.