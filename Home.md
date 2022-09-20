## LT-SPICE Example Files for the Circuit Book

LT-SPICE is an analog simulator based on [SPICE](https://en.wikipedia.org/wiki/SPICE). It is a freeware software (with no capabilities limitations) that can be downloaded from _Analog Devices_ [website](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html). It ships with a library of SPICE models from Analog Devices, Linear Technologies, Maxim Semiconductors and other vendors. 

## LT-SPICE Installation
Installation of LT-SPICE is straightforward. LT-SPICE is a freeware software available for MAC and Windows that can be downloaded from 
[Analog Devices website](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html).

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/LT-SPICE-1.png" alt="LT-SPICE WEB" width="50%">
</div>

In the website there are also links to video tutorials and other learning resources.

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/LT-SPICE-2.png" alt="LT-SPICE WEB" width="50%">
</div>

## Mac tutorial
This tutorial is based on the one by Prof. Tuttle available [here](http://tuttle.merc.iastate.edu/spice/LTspice_mac_intro.pdf). In this simple tutorial, you will learn the details of using LTspice on a Mac and how to set up and analyse a circuit. The Mac and Windows versions of LT-SPICE are quite similar, but there are some differences that can be confusing. This tutorial is intended to gain a better understanding of the simulator and get rid of this initial confusion.

In this tutorial you will perform a DC analysis on a simple resistive circuit. The focus here is on the the simulation setup, not on the details of the specific circuit. Once you have become expert in setting up circuits in LT-SPICE, you will be able to analyse more complex circuits and to perform more advanced simulations. 

There are basically three differences between Mac and Windows version:
1. The first difference we note is that the Mac version presents a very spartan user interface. Nearly all interaction occurs through contextual pop-up menus. The pop-up menus are activated by clicking the right mouse button.
2. The second difference we note is that on Windows, the simulation details are set up using a standard dialog box. Conversely, on macOS, the simulation is specified using explicitly spice directive statements which are embedded in the schematic. This is not difficult, but it requires a previous knowledge of the spice directive statements.
3. The third difference is that the Mac version has some weaknesses in presenting the simulation results. In particular, DC results are a bit awkward on the Mac. Also, the tools for manipulating graphs are not quite as complete as on the Windows version. However, there are workarounds to the few shortcomings. Certainly, the differences are not serious enough to keep you from using your preferred computing platform.

### Drawing Circuit Schematic
First draw the circuit schematic as depicted below.

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/mac-tutorial-01.gif" alt="Mac-tutorial" width="80%">
</div>

Launch LT-SPICE. A __Welcome to LTspice__ dialog appears with some options for opening files. Choose __Start a new, blank schematic__. An empty schematic-drawing window opens. You should probably give the file a name and save it. If we use the __File→Save__ menu option, the file will be saved with a generic name like __Draft1.asc__ in a folder named __LTspice__ that has been created the documents folder of your user directory. If you use the __File→Save As__ option, you can choose the name and location for the file. In the future, you can open existing files using __File→Open__ or by double-clicking the file icon in the finder.

To place a component right-click somewhere within the schematic window. From the pop-up menu, choose __Draft→Component__. The __Select Component Symbol__ dialog opens. You could scroll through the items list to find the component, but it is easier to use the search box and type the name of the component you are looking for. There are also keyboard shortcut for the components; for example, you can type `r` to place a resistor, `c` to place a capacitor, `l` to place an inductor and `g` to place a ground.

To place another component you have first to hit `ESC` key and then select another component as described previously in this tutorial. While a component is still attached to the cursor, there are a couple of actions that we could use to change the orientation.
 1. __Option-R__ (or __command-R__) rotates the component clockwise by 90°.
 2. __Option-E__ (or __command-E__) flips the component left-right (i.e. around a vertical axis).
 3. __Control-Z__ undoes a previous command.

All these actions can be also performed later during circuit editing.


You can wire the components together using the wire tool. To do that right-click and choose __Draft→Wires__ from the pop-up menu. The cursor turns into a giant pair of cross-hairs that extend horizontally and vertically across the entire window. These are helpful in aligning the placement of the wires. Note that the wire tools allows you drawing multiple wires, to stop drawing you must press `ESC` key.

Finally, don't forget to add a __global ground__ to your circuit. Every SPICE circuit is required to have a ground connection (which SPICE labels as node 0) since all the nodal voltages of a circuit are computed with respect to this ground. A common SPICE user error is forgetting to include a ground. The result will be an error message when the simulation is started. 

To place a ground you can either use the keyboard shortcut `g`or right-click and choose __Draft→Net Name__ from the pop-up menu. In this case, when the __Enter Net Name dialog__ appears you must select the option __GND (global node 0)__ and then click OK.

Note that there is only one __node 0__ in a circuit, but you can use multiple ground symbols in the schematic. Every ground symbol will be treated as being connected to __node 0__. For example, in the case of the tutorial circuit, you could have connected individually to ground the voltage source, the current source and resistor $R_1$. Using multiple ground symbols is a good option to simplify wiring in complex schematics.

### Edit nets, component values, and names
Next, you need to enter specific values for the components. If desired, you can also change the reference names and label the nets (nodes) of the circuit as shown below.

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/mac-tutorial-02.gif" alt="Mac-tutorial" width="80%">
</div>

To change component values, hover the mouse over the component (note that the cursor changes to a _pointing finger_ icon) and then right-click to bring up a dialog where the value can be changed. Enter the desired value and click OK. Observe that SPICE treats units as optional. SPICE knows that a voltage source value needs to be in volts, a resistor value needs to be in ohms, etc. Unit prefixes can be used. For example, a $1000~\Omega$ resistor could be listed in SPICE as `1k` (note that SPICE is case insensitive so you could use indistinctly both uppercase and lowercase letters). 

### Configuring the analysis
The next step consists in configuring LT-SPICE for simulation. This entails choosing the king of analysis to perform. In this tutorial you will run a DC operating point analysis. This is where LT-SPICE for Mac substantially differs from the Windows version. On Mac, the simulator uses text commands from the original text-file-input version of SPICE and embeds them into the schematic as depicted below. 

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/mac-tutorial-03.gif" alt="Mac-tutorial" width="80%">
</div>

The Window version of LTspice and other simulators like P-SPICE use dialog boxes to enter information about analysis type. The relevant command to run a DC operation point analysis is `.OP`. To invoke it, right-click out away from the circuit to open the pop-up menu, then choose __Draft→SPICE Directive_. In the dialog box that opens, type `.OP` (recall that SPICE is case-insensitive, so it does not really matter whether you use uppercase letters or not).

### Running the simulation and displaying the results
Finally, you are ready to simulate and see the results. There are several ways to see DC voltages and currents, and each will be described in the sequel. To begin the simulation, right-click in an open area of the drawing window and choose the __Run__ menu item from the pop-up. Or click the __Run icon__ (i.e., the running man) at the top of the window. Assuming that there were no run-time errors in the simulation, a blank window will open like shown below. The window is for plotting the simulation results. Since making a plot for DC values is very unusual, just close that window for now.

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/mac-tutorial-04.gif" alt="Mac-tutorial" width="80%">
</div>

In LT-SPICE, the simplest way to see all of the DC results is to examine the log file that is created during the simulation. Right-click the mouse and from the pop-menu choose __View→SPICE Error Log__. The window that opens has the DC node voltages and component currents.
By default, nodes are labelled as __nxxx__ being _xxx_ a number (e.g. 001, 002, 003, etc.). Recall that the reference node (i.e., ground) is labelled as __0__. Node labels are automatically assigned by LT-SPICE when building the schematics and the user cannot automatically know which node is which. This is the reason why assigning a known label to a node as done before is a good practice.
Alternatively, when using default node numbering, you can go back to the schematic window and hover the mouse over a node. In the toolbar at the top of the window, there will be a message specifying the node number.

The simulation log reports the voltages at each node and the currents through all the components. Even this is not the case for this tutorial, in some cases you may observe negative currents in the simulation log. This peculiarity is due to the way in which SPICE defines current direction. To understand it is better showing the textual __netlist__ created by the simulator. A netlist is a text files that represents the circuit components and how they are connected. To view it, right-click and from the pop-up menu choose __View→SPICE Netlist__. A window opens, showing the text file that defines the circuit for SPICE as depicted below

<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/figs/mac-tutorial-5.png" alt="Mac-tutorial" width="80%">
</div>

Each line corresponds to one component, with a name, the node connections, and the value. SPICE always defines current as positive flowing from the first node to the second. For example, resistor $R_2$ is defined between $b$ and $a$. So for $R_2$, the current is considered positive flowing from $b$ and $a$. Thus negative currents, when they are present, are actually flowing in the opposite direction.

## Windows tutorial

## Contents

### The Basics
1. Example 1: The voltage divider.
2. Example 2: Parametrised Resistors.
3. Example 3: Potentiometer.
4. Example 4: Ohm's Law I.
5. Example 5: Ohm's Law II.
6. Example 6: Ohm's Law III.
7. Example 7: The current divider.
8. Example 8: Equivalent Resistance.