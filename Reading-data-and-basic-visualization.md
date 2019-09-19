Assuming you have a data file named `ori_002.rdf` and a experiment parameters file named `ori_002.ini` located in the `Documents/neurobootcamp` folder:

```julia
# we will need this later...
import Pkg
Pkg.add("Colors")

using RDF

datadir = joinpath(homedir(), "Documents", "neurobootcamp")
rdffile = joinpath(datadir, "ori_002.rdf")
inifile = joinpath(datadir, "ori_002.ini")

# make sure we got the paths correct
if !isfile(rdffile)
    error("File \"$(rdffile)\" does not exist!")
end

if !isfile(inifile)
    error("File \"$(inifile)\" does not exist!")
end

# get access to the underlying data and associated experiment parameters
rdf = RDFFile(rdffile)
param = RDFParams(inifile)

# print the type of experiment, in this case orientation
println(param["varying"])

# or just (this only works from the console)
param["varying"]

# print a summary of all the parameters by typing the name of the variable then [ENTER]
param

# read in the event channel from the data file
#   <codes> are event codes (1 (0x01) - 255 (0xff))
#   <times> are the times at which each event occurred 
codes, times = read_channel(rdf, 2)

# get the label for each trial (in this case, the orientation)
labels = trial_labels(param, codes)

# read in the data (voltage over time)
d, _ = read_channel(rdf, 1);

# let's plot the data and the events
using PyPlot, Colors
plot(sample_times(d), d)

# now we're going to draw a vertical line for each event (each in a different color)
# first, we need a list of the unique events in case we had repeats
ulab = unique(labels)

# generate a unique, distinguishable color for each condition
colors = distinguishable_colors(length(ulab))

# small function to facilitate converting the output of distinguishable_colors() to a
# regular array of the form [r, g, b]
get_rgb(x::RGB) = [red(x), green(x), blue(x)]

for k = 1:length(ulab)
    # now, find all the events of the "first type"
    kl = findall(isequal(ulab[k]), labels)

    # the format is  x11, x21...  y11, y21, so given x*1 == x*2 we get vertical lines
    #                x12, x22...  y12, y22

    hl = plot([times[kl]', times[kl]'], [-0.5, 1.0], "--", color=get_rgb(colors[k]), linewidth=3)[1]

    # we're only going to label on line per condition are all have the same color
    hl.set_label("$(ulab[k])")
end

# display the legend
legend()

# now lets extract the time of each spike from the voltage trace / data
ts = spike_times(d)

# and draw a green dot at the peak of each spike on our existing plot
plot(ts, ones(length(ts)), ".", color="green")

```