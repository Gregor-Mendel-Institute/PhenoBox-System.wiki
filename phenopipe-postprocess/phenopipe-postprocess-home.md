# Phenopipe Postprocessing Server

On this server the postprocessing of the IAP analysis results will be performed. 
You have the possibility to upload your own R scripts to this server which you can select to be applied on the results 
via the web interface. 
This enables you to run your scripts in an automated way on a powerful server with more resources than your local machine.

## System Requirements
<!-- TODO Version numbers -->
* *nix operating system
    * Tested on Scientific Linux 6
* Java Runtime Environment
* MongoDB

An R installation is not required because we internally use [Renjin](http://www.renjin.org/) to execute the R scripts. 
This results in faster code execution than standard R and additionally we can easily communication between the Java 
server code and the actual R scripts and can execute multiple scripts in parallel.

[Setup](phenopipe-postprocess-setup)

[R Scripting](r-scripting/r-scripting-home)
