## The voltage divider
This example is a simple transient analysis (`.tran`) to analyse the time behaviour of voltage divider made by resistors $R_1$ and $R_2$.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-001/example-001.png" alt="Voltage divider" width="50%">
</div>
After performing the simulation you should observe a constant voltage as the one depicted in the figure below.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-001/simulation-001.png" alt="Voltage divider simulation" width="50%">
</div>
Check that the simulation result matches the theoretical value computed as:

$$V_{out} = \frac{R_2}{R_1 + R_2}\times V_{in}$$

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-001/example-001.asc).

## Parametrised resistors
In some cases it is more convenient to parametrise the values of the network components using the `.param` SPICE directive.
This allows changing the component values only in the `.param` directive. The changes are automatically reflected in the circuit. This example is the same voltage divider as in Example 1, but this time resistors $R_1$ and $R_2$ are expressed as network parameters who's values are specified in the `.param` SPICE directive.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-002/example-002.png" alt="Parametrised resistor" width="50%">
</div>

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-002/example-002.asc).

## The potentiometer
LT-SPICE does not have a potentiometer in its component library. To simulate the behaviour of a potentiometer two stacked parametrised resistors can be used as depicted in the Figure.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-003/example-003.png" alt="Potentiometer" width="50%">
</div>

The position of the wiper is simulated by a parameter $w$ initially set to $50$. This means that, by default, the wiper is set at the middle (i.e., $50$%) of its full range. The parameter $R_p$ represents the potentiometer maximum value, thus the two halves resistances $R_{p_a}$ and $R_{p_b}$ are computed as follows:

$$R_{P_a} = (1 - \frac{w}{100}) \times R_p$$

and 

$$R_{P_b} = \frac{w}{100} \times R_p$$

Observe that it out be $R_p = R_{p_a} + R_{p_b}$.

The figure below shows the simulation output with $w = 50$.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-003/simulation-003.png" alt="Potentiometer simulation" width="50%">
</div>

With this configuration is $R_{p_a} = R_{p_b} = 2 \textrm{K}\Omega$, thus the voltage drop on both halves is the same and equal to $2.5 \textrm{V}$. You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-003/example-003.asc).

## Ohm's Law I
This example is a very simple circuit configuration to prove Ohm's Law through a simple DC (`.op`) analysis that allows computing voltage $V$ and current $I$ across resistor $R$.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-004/example.png" alt="Ohm's Law I" width="50%">
</div>
Voltage and currents can be determined either graphically or textually as depicted in the figure below.
<div align="center">
<p float="left">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-004/simulation-004-a.png" alt="Ohm's Law I simulation" width="32%">
&nbsp;&nbsp;&nbsp;
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-004/simulation-004-b.png" alt="Ohm's Law I simulation" width="30%">
</p>
</div>
Simulation leads to $V=10\textrm{V}$ and $I=100\textrm{mA}$, which yields the expected value $R=\frac{10}{100 \times 10^{-3}} = 100\Omega$.

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-004/example-004.asc).

## Ohm's Law II
The previous example proved the Ohm's Law for a single pair current-voltage across the resistor. To evaluate Ohm's law for several voltages, you may run a DC sweep analysis on the voltage source and plot the current measured for that boas condition.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-005/example-005.png" alt="Ohm's Law II" width="50%">
</div>
The figure below show the simulation result.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-005/simulation-005.png" alt="Ohm's Law II simulation" width="50%">
</div>
The current-voltage characteristic is linear as expected. 

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-005/example-005.asc).

## Ohm's Law III
Another way to prove the Ohm's law is showing that, for a given voltage, a linear relationships holds between the resistance $R$ and the inverse of the current $I$ through the resistor. This can be accomplished by performing a _parametric step analysis_ on the resistor $R$ and measuring $\frac{1}{I}$ at each iteration.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-006/example-006.png" alt="Ohm's Law III" width="50%">
</div>

As expected the relationship is linear as shown in the figure below.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-006/simulation-006.png" alt="Ohm's Law III simulation" width="50%">
</div>

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-006/example-006.asc).

## The current divider
This example demonstrates the current divider rule using a DC operating point analysis (`.op`).
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-007/example-007.png" alt="Current divider" width="50%">
</div>

Currents can be determined either graphically or textually as depicted in the figure below.
<div align="center">
<p float="left">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-007/simulation-007-a.png" alt="Current divider simulation" width="33%">
&nbsp;&nbsp;&nbsp;
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-007/simulation-007-b.png" alt="Current divider simulation" width="30%">
</p>
</div>
As expected $I_{in}=I_{R_1} + I_{R_2}$.

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-007/example-007.asc).

## Equivalent resistance
The equivalent resistance is the combination of the resistances (series- or parallel-connected) of a network. The equivalent resistance can be computed by applying the Ohm's Law at the input of the network as:
$$R_{eq} = \frac{V_{in}}{I_{in}}$$
Where $V_{in}$ is the input voltage at the network terminals, and $I_{in}$ is the input current in the network. 
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-008/example-008.png" alt="Equivalent resistance" width="50%">
</div>
The computation can be accomplished by running a DC analysis (`.op`) and then plotting $\frac{V_{in}}{-I_{in}}$ which yields, as expected, to $R_{eq}=25\textrm{K}\Omega$ as shown in the figure below.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-008/simulation-008-a.png" alt="Equivalent resistance simulation" width="50%">
</div>
The reason for inverting $I_{in}$ taking it negative can be understood from the figure below.
<div align="center">
<img src="https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-008/simulation-008-b.png" alt="Equivalent resistance simulation" width="50%">
</div>
Observe that LT-SPICE assumes $I_{in}$ as negative (hence going out and not in from the network). Consequently we must invert the current to obtain a positive resistance. 

You can download the LT-SPICE schematic (`.asc`) using this [link](https://github.com/gcornetta/the-circuit-book/blob/main/simulations/basic/example-008/example-008.asc).