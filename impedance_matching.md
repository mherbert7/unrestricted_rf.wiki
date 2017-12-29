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
`para-ind-seri-cap` - an inductor in parallel with the load and a capacitor in series with the line.  
`seri-ind-para-cap` - an inductor in series with the load and a capacitor in parallel with the line.  
`seri-cap-para-ind` - a capacitor in series with the load and an inductor in parallel with the line.  
## Single stub matching
### Shunt stub
Match a 60-80j load to a 50 ohm line using a single shunt stub at 2 GHz.   
Input  
`im.match_single_shunt_stub(50, 60-80j, 2e9)`  
Output  
`{'oc': [(0.11042321863830025, 0.34497462163589149), (0.2594445306228258, 0.15502537836410854)], 'sc': [(0.11042321863830025, 0.094974621635891501), (0.2594445306228258, 0.40502537836410857)]}`  
A dictionary of open-circuit ('oc') and short-circuit ('sc') solutions. Each solution is a (distance-from-load, stub-length) pair of wavelength multipliers! For example, from the above output we could use a short circuit shunt stub that is 0.11\*wavelength from the load with a length of 0.095\*wavelength.  
To compare the different solutions for bandwidth, you can plot the reflection coefficient magnitude over frequency using:  
`im.match_single_shunt_stub(50, 60-80j, 2e9, plot=True)`  
The data is identified based on whether the stub was open-circuit ('oc') or short-circuit ('sc') and the distance from the load that the stub is placed.  
### Series stub
Match a 100+80j load to a 50 ohm line using a single series stub at 2 GHz.  
Input  
`im.match_single_series_stub(50, 100+80j, 2e9, plot=True)`  
Output  
`{'oc': [(0.46337321760116423, 0.10236866985856283), (0.11974380977679012, 0.39763133014143714)], 'sc': [(0.46337321760116423, 0.35236866985856286), (0.11974380977679012, 0.1476313301414372)]}`  
## Double stub matching  
Double stub matching is generally used with variable length stubs to tune the response. The distance between the first stub and the load and the separation between the stubs is fixed. The function below determine stub length for double shunt stubs. To match a 60-80j load to a 50 ohm line at 2 GHz with double stubs, with the separation between the stubs being 1/8 of a wavelength, use:  
Input  
`im.match_double_stub(50, 60-80j, 2e9, 0, 0.125, plot=True)`  
The fourth argument (the distance from the first stub to the load) is 0 as the 60-80j load has already been adjusted by the user so it is adjacent to the first stub.  
Output  
`{'oc': [(0.14647387907322201, 0.20422478683966136), (0.48191188546880948, 0.3497753099052725)], 'sc': [(0.39647387907322201, 0.45422478683966133), (0.23191188546880945, 0.099775309905272516)]}`  
The function returns a dictionary of open-circuit and short-circuit solutions. Each tuple is a pair containing the length of the first stub (closest to the load) as its first entry and the length of the second stub as its second entry. All lengths are in wavelengths. Use the `plot=True` option to compare the bandwidths of the options.  
# To do
Quarter wave  
Binomial matching  
Chebyshev matching  
Plot of reflection coefficient upload?  