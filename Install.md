### Install required packages
```julia
import Pkg
Pkg.add(Pkg.PackageSpec(url="https://github.com/scottiealexander/RDF.jl"))
Pkg.add("Revise")
Pkg.add("PyPlot")
```

### Move to a suitable folder
```julia
nbcdir = joinpath(homedir(), "Documents", "neurobootcamp")
if !isdir(nbcdir)
    mkdir(nbcdir)
end
cd(nbcdir)
```

### Initialize our project!
```julia
Pkg.generate("NBC")
```