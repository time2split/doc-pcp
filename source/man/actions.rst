Action command
==============

An *action command* is the main element of `pcp`, it consists on a procedure to be executed.
It is composed by its *action name* and its *arguments*.

An action command can be viewed as a function call to be executed in the `pcp` execution environment.
The arguments are a sequence of variable/value pairs used as the input of the action command.

(The :ref:`action command list <action command list>` references all existing actions.)

Writing an action command
-------------------------

.. highlight:: c
An action command can be written directly on a C source file with a pragma directive::

    #pragma pcp <CMD> <ARGUMENTS>

Or in a ``.pcp`` file which can contains multiple action commands::

    <CMD> <ARGUMENTS> <END OF LINE>

.. note::

    A single action command can expand to multiple lines using the ``\`` escape character before the new-line character.

The arguments are written following the `variable assignment syntax<EL-var>` and they can use some :doc:`pre-defined variables </man/variables>`.

.. important::
    The order of the arguments is significative: they are read from left to right.

    If an already existing argument is set then its assignment can rewrite its last value.


Subject of an action command
----------------------------

Some commands (from the :doc:`generate` family) are waiting for the next C element to be read before their execution.
This C element will become the *subject* of the action command.

Let's take a simple example::

    #pragma pcp generate prototype targets="file.h"
    int oneFunction(void){
        // ...
    }

This action command query to generate the prototype of the next function definition (the code to be produced will be copied later in a valid area of the file ``file.h``).
The action command is read first, but it must wait for the next C element (the function definition) to be read before it can produce code for the prototype.

.. It is possible than the execution of some actions produces more action commands to execute hereafter.


File of action commands
-----------------------

A directory can contains a special action command file named ``config.pcp``.
Its action commands are executed when the directory is opened (before reading its files) and the produced configuration will be used for all the file in the directory and its sub-directory, unless the configuration is overriden in some sub directories.  

(To implement)
Any other file ``<NAME>.pcp`` act in the same manners before the reading of a C source file ``<NAME>.[ch]``.
The configuration generated will be set for the source file.