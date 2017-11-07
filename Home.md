TRASHCAN Knowledge Base
=======================

Let's use this wiki to capture any useful information for the project. If you are not familiar with Markdown take a look at the [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo). If you want to clone this wiki with git use:
```
$ git clone https://bitbucket.org/utkece651/trashcan.git/wiki
```

# Helpful links
* http://www.opensocfabric.org/home.php -- OpenSOC Fabric appears to be doing the same thing that we want to do.
* https://github.com/ucb-bar/chisel-tutorial -- Tutorial for chisel.
* https://github.com/ucb-bar/chisel-template -- Template for new chisel work.
* https://chisel.eecs.berkeley.edu/doc/chisel-cheatsheet3.pdf -- Really nice looking cheat sheet for chisel3.
* https://github.com/ucb-bar/chisel-tutorial/wiki/How-to-Read-the-Router-Example -- Example for chisel that goes over how to build a router. Could use this as a starting point for our router.
* http://docs.scala-lang.org/cheatsheets/index.html -- Useful cheatsheet for scala.

# Notes
## Presentation
* Open SoC has all of their presentations. We could use their material for Chisel and OpenSoC.

## OpenSoC
* Doesn't use Chisel 3. OpenSoC Fabric uses Chisel 2.2.27. However it doesn't work with chisel 2 and you have to change it to chisel 3 for it to work.
* Change chisel version to latest version.
* Can choose dimensions of topology and number of routers for each dim.
* Need to write a chisel function to convert custom packets to OpenSoC Flits.
* Performs dimension-order routing for the mesh. This means that it routes the same as epiphany. The packets perform all of the hops in the X dimension before taking hops in the Y. This makes the routing inherently deadlock free because it prevents cyclic dependencies.
* The channel with the lowest index connects to the local endpoint.
* The topology class exposes the injection and ejection channels and will likely be what the BOOM core connects to.
* VC stands for Virtual Channel
