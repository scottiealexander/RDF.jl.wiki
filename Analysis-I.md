Continuing where we left off with **Visualizations II**:

```julia
# another sub-module from NeuroBootcamp that we need
using NeuroBootcamp.Spk

# segment the data, that is construct a bins x trials matrix for each unique condition
# data is a vector of matrices (1 per condition), ulab is the corresponding labels
# NOTE that we exclude the final event as that is the end-of-experiment marker, not
# a stimulus onset (like the others)
data, ulab = segment(ts, times[1:end-1], labels, 0.0, dur, 0.02);

# in a sense, data[1] is like a raster plot only including condition 1 where
# a entry of 0 indicates no spike, and a 1 (or more) indicates spikes

# pre-allocate our vector of mean spike-counts
response = zeros(length(ulab))

for k = 1:length(ulab)
    # we just simply count the total number of spikes across all trials, and divide
    # by the number of trials of that type (number of columns in data[k])
    response[k] = sum(vec(data[k])) / size(data[k], 2)
end

# and plot it
plot(ulab, response, linewidth=3)
xlabel("Orientation (degrees)", fontsize=14)
ylabel("Mean spike count", fontsize=14)

```