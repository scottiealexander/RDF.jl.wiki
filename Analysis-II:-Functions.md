Now let's put everything we've learned together in a function.

1. Open the folder you created during the setup in Atom or whatever text editor you prefer. The folder's location should be: `Documents/neurobootcamp/NBC`. Within `Documents/neurobootcamp/NBC` there should be a folder called `src` which contains a file called `NBC.jl`. Open that file. It should contain only a single function called `greet`, something like:

```julia
greet() = println("Hello world")
```

Delete that function. So now your file should look like this:

```julia
module NBC

end
```

Now we're ready to begin! Add a function stub that we will fill in (add it between `module NBC` and `end`, s your file should look like:
```julia
module NBC

function analyze(rdffile::String, inifile::String)
    # this is where our code will go! (and this is a comment, any text following a '#' character)

    # Step 1: construct our RDFFile and RDFParams just like we did in part I

    # Step 2: from the RDFFile, read in the codes and times from the event channel (channel 2)
    #         Hint: use the read_channel() function

    # Step 3: convert the codes to labels using our RDFParams
    #         Hint: use the trial_labels() function

    # Step 4: read in the voltage data from channel 1

    # Step 5: extract the spike times from the voltage data
    #         Hint: use the spike_times() function

    # Step 6: get the trial duration and temporal frequency from our RDFParams, just like we did in part II

    # Step 7: segment the data by condition, just like we did in Analysis I

    # Step 8: pre-allocate a vector to hold the mean neural response to each condition (see Analysis I)

    # Step 9: calculate the mean neural response for each stimulus condition (see Analysis I again)

    # Step 10: plot the neural response a a function of condition (again, see Analysis I)

end

end
```

Now let's fill in our function! Refer back to the previous parts as needed:
* [Part I: Reading in the data](https://github.com/scottiealexander/RDF.jl/wiki/Reading-data-and-basic-visualization)
* [Part II: Visualizations](https://github.com/scottiealexander/RDF.jl/wiki/Visualization-II)
* [Part III: Analysis](https://github.com/scottiealexander/RDF.jl/wiki/Analysis-I)
