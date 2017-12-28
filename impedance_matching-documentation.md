# Introduction
This package performs matching calculations between a transmission line and a load.
## Importing
`import impedance_matching as im`
# Examples
## L-section matching
The function `match_lumped` is used to perform an L-section match between a line and a load. It compares two solutions and returns the one with the better bandwidth (below a reflection magnitude of 0.2). 
### Example 1
Given a load of 200-j100 $\alpha$

