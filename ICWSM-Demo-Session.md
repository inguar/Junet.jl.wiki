![logo](https://raw.githubusercontent.com/inguar/Junet.jl/master/doc/readme/logo.png)

# Welcome to Junet!

Junet is a new network analysis package for [Julia language](https://julialang.org) that seeks to be a fast and hackable alternative to mainstream network analysis libraries such as NetworkX, igraph, and graph-tool. Junet aims to make it straightforward to implement new complex algorithms and make them efficient. With it, you can write concise Julia code with performance on par with analogous C/C++ code and have unparalleled control over memory consumption.

Jump to:
[Video](http://youtu.be/CIQZYLpUqGA) | 
[Paper](https://aaai.org/ocs/index.php/ICWSM/ICWSM17/paper/view/15708/14894) |
[Demos](https://github.com/inguar/Junet-demos) |
[Source code](https://github.com/inguar/Junet.jl)


### What is Julia?

Julia is a high-level, high-performance dynamic programming language for numerical computing. It has a similar syntax to Python and R, but has much faster execution speeds. For a quick overview of its syntax, you can see the great ["Learn Julia in Y minutes"](https://learnxinyminutes.com/docs/julia/).

# Use Junet

To start using Junet, you need an access to environment with Julia installed and fully configured. There are two options for that:

### Option 1. JuliaBox
JuliaBox is a free service that allows you to run Julia code through your browser. This is the fastest way to get started and is preferred for this demo session. However, it's not suitable for serious work: since JuliaBox is a free service, the execution times tend to be rather long. Also, serious workloads are discouraged since all code runs for free on public servers.

1. Open [JuliaBox](https://juliabox.com) and log in using any of the available methods.

2. Switch to "Console" tab and paste the following command:

   ```shell
   source <(curl -s https://raw.githubusercontent.com/inguar/Junet-demos/master/deploy.sh)
   ```

   This command downloads the script that installs Junet and downloads the demo files locally. This step may take a while.

3. You're all set!

   Switch back to "Jupyter" tab and open the "Junet-demos" folder. You can open any of the files inside, run their code, and see the output.

### Option 2. Local installation
You can install Julia and Junet on your own computer or server. This is a more time-consuming way, but it imposes no limitations the on workloads you can run.

1. Install Julia

   Choose Julia 0.5 from the page `https://julialang.org/downloads/` and install it.

2. Install Jupyter Notebook

   Please refer to instructions at `http://jupyter.org/install.html`.

3. Install IJulia and Junet

   Open Julia and run the following commands:

   ```julia
   Pkg.add("IJulia")
   Pkg.clone("git://github.com/inguar/Junet.jl.git")
   ```

4. Run the Jupyter Notebook

   In your terminal, type `jupyter notebook` to run it. A browser window will open and you will be able to create and open the notebooks. You can download the notebooks specially prepared for this demo session from `https://github.com/inguar/Junet-demos`.
