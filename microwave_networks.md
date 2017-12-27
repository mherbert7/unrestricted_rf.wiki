Back to [[Home|Home]]
# Introduction
This package allows for the simple calculation of S and ABCD parameters for various types of two-port networks. It also has the capacity for cascading N two-port networks to generate a single set of S parameters and ABCD parameters.

## Importing
`import network as nw`

# Examples
For all of these examples, the characteristic impedance will be 50Ω. 

## Series type network
Here, our network is simply a series resistor of 100Ω. The matrices will be explicitly shown here, but not for subsequent examples.
### Initialisation
`my_network = nw.network('series', 50, 100)`
### Testing
#### Retrieving the ABCD matrix
Input  
`my_network.abcd`  
Output  
`matrix([[   1.,  100.],
        [   0.,    1.]])`  

#### Retrieving the S matrix
Input  
`my_network.s`  
Output  
`matrix([[ 0.5,  0.5],
        [ 0.5,  0.5]])`  

#### Retrieving the S matrix magnitudes in dB
Input  
`my_network.s_db`  
Output  
`matrix([[-6.02059991, -6.02059991],
        [-6.02059991, -6.02059991]])`    
  
## Shunt type network
Here, our network is a shunt resistor of 100Ω.
### Initialisation
`my_shunt = nw.network('shunt', 50, 100)`

## Transmission line type network
Here, our network is a length of lossless transmission line with a phase constant of 9 radians per unit length, and a length of 1.68m.

### Initialisation
`my_transmission_line = nw.network('transmission_line', 50, 9, 1.68)`

## Transformer type network
Here, our network is a transformer with a turns ratio of 3:1.

### Initialisation
`my_transformer = nw.network('transformer', 50, 3)`

## Pi-pad type network
Here, our network is a pi-pad, with resistors (from left to right) of 292Ω, 18Ω, and 292Ω. This will approximately form a 3 dB attenuator.

### Initialisation
`my_pi_pad = nw.network('pi_pad', 50, 292, 18, 292)`

Check that it is a 3 dB attenuator:  
`my_pi_pad.s_db`  
returns  
`matrix([[-52.17946132,  -3.03447057],
        [ -3.03447057, -52.17946132]])`  
  
This shows S12 and S21 as approximately 3 dB, and S11 and S22 as well matched.

## Tee-pad type network
Here, our network is a tee-pad, with resistors (from left to right) of 14Ω, 82Ω, and 14Ω. This will approximately form a 5 dB attenuator.

### Initialisation
`my_tee_pad = nw.network('tee_pad', 50, 14, 82, 14)`

This should come out with S12 and S21 as approximately -5 dB, and S11 and S22 as well matched.

# TODO:
-ABCD network  
-S network  
-Cascaded network