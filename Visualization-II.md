Continuing where **Reading data and basic visualization** left off, let's make some simple visualizations by breaking the data up by trial, then collapsing across cycles:

```julia
# if you still have a plot open I would suggest running:
close("all")

# we need access to code contained in the NeuroBootcamp package, in particular the SpkPlot sub-module
using NeuroBootcamp
using NeuroBootcamp.Spk

# if you haven't already...
using PyPlot

# trial duration in seconds
dur = param["duration"]

# drift rate of the grating in cycles-per-second
tf = param["temporal_frequency"]

# make a raster plot, each row is a trial, each dot is a spike
plot_raster(ts, times, dur)

# for the next plots we'll be "binning" the data, this is our bin size in seconds
bin_size = 0.02 # 20 milliseconds

# now let's collapse across trials, sort of like summing "across the rows" of the raster plot
# first, construct a "PSTH" (we'll talk about this)
bins = 0:(floor(Int, dur / bin_size) - 1)
p = psth(ts, times, bins, bin_size)[1]

# let's look at what this looks like by plotting the bins x trials matrix as an image
imshow(p)

# now, we sum "across each row" to make the total "psth"
plot(sum(p, dims=2))

# now let's look at the response as a function of the phase of the grating
# as each cycle of the grating is kind of a mini-trial, so we're taking the
# last plot and sort of "folding" and "summing" across cycles of the stimulus
plot_cycle_mean(ts, times, dur, tf, bin_size=bin_size)

```