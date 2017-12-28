Back to [[Home|Home]]  
# Introduction
This package performs matching calculations between a transmission line and a load.
## Importing
`import impedance_matching as im`
# Examples
## L-section matching
The function `match_lumped` is used to perform an L-section match between a line and a load. It compares two solutions and returns the one with the better bandwidth (below a reflection magnitude of 0.2). 
### Example
Matching a load of 200-100j to a line with impedance 100 at a frequency of 500 MHz.  
Input  
`im.match_lumped(100, 200-100j, 500e6)`  
Output  
`('para-ind-seri-cap', 4.6138691504988547e-08, 2.5989893374455867e-12, 280000000.0)`  
The solver suggests using an inductor in parallel with the load with value 46.1 nH, followed by a capacitor in series to the line with a value of 2.6 pF. This achieves a bandwidth of 280 MHz (reflection coefficient magnitude below 0.2). To see a plot of this solution, use:  
`im.match_lumped(100, 200-100j, 500e6, plot=True)`  
### Possible outputs
The solver will return a tuple containing four values, the chosen L-section matching option, the value of the first component, the value of the second component, and the bandwidth. The four possible options are:  
`para-cap-seri-ind` - a capacitor in parallel with the load and an inductor in series with the line.  
`para-ind-seri-cap` - an inductor in parallel with the load an a capacitor in series with the line.  
`seri-ind-para-cap` - an inductor in series with the load and a capacitor in parallel with the line.  
`seri-cap-para-ind` - a capacitor in series with the load and an inductor in parallel with the line.  
### Single stub matching
Match a 60-80j load to a 50 ohm line using a single shunt stub at 2 GHz.   
Input  
`im.match_single_shunt_stub(50, 60-80j, 2e9)`  
Output  
`{'oc': [(0.016563482795745037, 0.051746193245383723), (0.038916679593423868, 0.023253806754616281)], 'sc': [(0.016563482795745037, 0.014246193245383725), (0.038916679593423868, 0.06075380675461628)]}`  
A dictionary of open-circuit ('oc') and short-circuit ('sc') solutions. Each solution is a (distance-from-load, stub-length) pair. For example, from the above output we could use a shunt stub 0.0165 metres from the load of length 0.0517 metres to match the load. 
# To do
Binomial matching  
Chebyshev matching  
Single stub matching  
Double stub matching  
Quarter-wave matching  
Plot of reflection coefficient upload?  