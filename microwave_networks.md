# Introduction
This package allows for the simple calculation of S and ABCD parameters for various types of two-port networks. It also has the capacity for cascading N two-port networks to generate a single set of S parameters and ABCD parameters.

## Importing
`import network as nw`

## Examples
For all of these examples, the characteristic impedance will be 50Ω.

### Series type network
Here, our network is simply a series resistor of 100Ω.
#### Initialisation
`my_network = nw.network('series', 50, 100)`
#### Testing
Input`my_network.abcd`
Output
`matrix([[   1.,  100.],
        [   0.,    1.]])`

`my_network.s`
`matrix([[ 0.5,  0.5],
        [ 0.5,  0.5]])`

`my_network.s_db`
`matrix([[-6.02059991, -6.02059991],
        [-6.02059991, -6.02059991]])`