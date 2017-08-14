Write a new module for the pipeline is quite easy if you know a little bit of html and javascript.  
  
The process of module creation is divided in four steps:
1. Perfectly understand your software command line and be sure what you want to do with it
2. Write installation instructions in the deployment scripts
3. Integrate the software in the modules present on the server and expose its interface
4. Create the wed interface that users will use

# The software command line
This pipeline is not a dark magic software.
The only thing done is to create a command line on a user command, execute it and send back an answer when the software ended (with some minor modifications to the output if needed).  
So, the first thing you need to do is perfectly understand what options you want to pass to your software and what files you need in input.
To explain all the steps we will take the dereplication module as example.  
  
## The dereplication example
### Basic command line
To create the dereplication module, we used the [vsearch software](https://github.com/torognes/vsearch).
The aim of a dereplication software is to compress all the identical sequences in a fasta file.
So, looking at the vsearch documentation we can create the following command line
```bash
vsearch --derep-fulllength <input_fasta> --output <output_fasta>
```
An output file different from the input file is a good practice to avoid unexpected behavior of your software and to allow the usage of the input file unmodified for other softwares.

### Define your specifications
The previous command line works fine but is not enough for our purpose.
For example, sometime we will have partially dereplicated input fasta.
So, the module must understand inputs with size annotations in the header.
This can be handled by the option --sizein of the command line.  
  
So, this example show that you need to specify exactly what you want before implementing the module.
Here is the complete list of the specifications for the dereplication tool and the command line correspondances:
* Read the input fasta understanding previous size annotations: --sizein option of vsearch
* Output the amount of each read in the header: --sizeout
* Output sequences on a unique line. By default vsearch output sequences in a multi-line format: --fasta_width 0
* Dereplacate all the sequences even when the sequence size is smaller than 32: --minseqlength 1
* Add an optional filtering threshold quantity: --minuniquesize <threshold>

When all the the options are defined, we can go to the next step and start programming the server side module.









