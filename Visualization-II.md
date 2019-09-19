Continuing where **Reading data and basic visualization** left off, let's make some simple visualizations by breaking the data up by trial, then collapsing across cycles:

```julia
# if you still have a plot open I would suggest running:
close("all")

# we need access to code contained in the NeuroBootcamp package, in particular the SpkPlot sub-module
using NeuroBootcamp
using NeuroBootcamp.SpkPlot

# trial duration in seconds
dur = param["duration"]

# drift rate of the grating in cycles-per-second
tf = param["temporal_frequency"]

# make a raster plot, each row is a trial, each dot is a spike
plot_raster(ts, times, dur)

# now let's look at the response as a function of the phase of the grating
# as each cycle of the grating is kind of a mini-trial
plot_cycle_mean(ts, times, dur, tf)

```