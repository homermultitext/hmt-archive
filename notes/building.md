Have mods to EditionBuilders.jl in dev branch, not yet published. 

Use it like this:

get EditionBuilders.jl, HmtArchive.jl and hmt-archive all in same container directory. Then from  HmtArchive.jl 

```julia
using Pkg
Pkg.develop(path="/Users/nsmith/Desktop/projects-cowork-repos/EditionBuilders.jl")
Pkg.instantiate()
```

and you're good to go with normal

```julia
using HmtArchive
hmt = adjacent()
writerc(hmt,"RELEASE")
```



