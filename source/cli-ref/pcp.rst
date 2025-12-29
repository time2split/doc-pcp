pcp
===

Synopsis
--------

**pcp** <*CMD*> [*OPTIONS*]

Description
-----------

:program:`pcp` is a tool for automatic generation of C boilerplate code like function prototypes.
The generated code does not alter the existing source code, it only **adds** the generated code into the target source files.

*CMD* is the pcp command to execute which value can be one of:

`process`
    Generate the code.
`clean`
    Clean the generated code and retrieve the initial source files.

Options
-------

.. program:: pcp

.. option:: pcp.paths

   (Default to ``'src/'``.)
   
   Paths to the directories to process (or clean).

   .. note::
        Multiple paths can be set in an array format::
            
            pcp.paths=['dir1/','dir2/']
        
        or::
            
            pcp.paths:'dir1/' pcp.paths:'dir2/'


.. option:: pcp.dir

    (Default to ``'pcp.wd/'``.)

    The directory in which pcp can produce any file needed for its executions.
    
    It can stores data to be remembered for future processing of the C files.
    Thus, it allows `pcp` to process only the updated C files and to let untouched the already generated ones.

.. option:: pcp.file.extension.pcp

   (Default to ``pcp``.)

   The file extension of a pcp instruction file.

.. option:: pcp.dir.config-file

   (Default to ``config.pcp``.)

   When a file with this name is encoutered into a C directory to process then its content is used to overwrite the configuration for this directory and its sub-directories.