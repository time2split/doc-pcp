For
===

:program:`for` defines some commands to execute for each C element encoutered according to a condition.

Synopsis
--------

.. highlight:: c

::

    for <FILTER> [ID]
        <COMMANDS>
    for end


For lifespan
------------

* A *for* definition defined in a `directory configuration file<config-dir>` stays valid in the same ways as the configuration.

* A *for* definition inside a C source file is valid only in this file. 

Example
-------

.. highlight:: c
The following `for` command permits to generate a prototype for each function definition encountered::

    #pragma pcp for (tags:["from.function","from.definition"])
    #pragma pcp generate prototype
    #pragma pcp for end

For clear
=========


Synopsis
--------

::

    for clear

Remove all the for definition defined in this file.