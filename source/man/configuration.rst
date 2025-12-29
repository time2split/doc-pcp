.. include:: /commons

Configuration
=============

The configuration stores variables intended to be used as the arguments of an `action command<actions>`.

The last configuration can be update with the `config action command</pcp-actions/config>`.


Layers of configuration
-----------------------

The goal of a `pcp <pcp>` process is to read each C element from as source file.
When it detects an `action command<actions>` then it calls that action with its effective arguments and the current configuration arguments to execute some sub-processing.

Before going for the read of an action command, different accesses must be done on the filesystem.

#. Opening a directory
#. Opening a C source file
#. Reading an action command into a C source file.

.. For the deeper access to be done, the previous accesses has to be done.
It forms multiple layers of accesses stacking on top of each other.
Each layer of access have its own configuration, created when the resource is firstly accessed.
The configuration of the last layer is composed of the existing configurations of the previous layers.

Only the configuration of the last layer can be modified.
Thus a variable from one of the previous layers cannot be changed, it can only be shadowed by `assigning a variable<EL-var-assign>` of the same name in the last configuration.
The previous configurations can be viewed as *default values* for the last configuration.


.. _config-dir:

Opening a directory
^^^^^^^^^^^^^^^^^^^

When opening a directory a new configuration is created.
The root directory is one of the ``pcp.paths`` `cli option</cli-ref/pcp>`.
When a sub-directory is read, a new configuration layer is stacked conserving the parent directory configuration.

The configuration of a directory can be set into a file ``config.pcp`` into the directory itself.
This file must contains the `action commands<actions>` to set the configuration.


Opening a source file
^^^^^^^^^^^^^^^^^^^^^

When opening a C source file a new configuration is created.
The configuration can be set directly into the file with `action commands<actions>`. 


Reading an action command
^^^^^^^^^^^^^^^^^^^^^^^^^

When reading a C source file a new configuration is created storing its arguments.
Then, when reading an action command ``<ACTION> <ARGUMENTS>``, an expansion procedure searches for special variables to be present in the argument list.


Configuration expansion
"""""""""""""""""""""""

``@config`` or ``@config@``
    Will expand to the variables stores in the global configuration and thus add them as command arguments in place.
``@config.<ID>``
    Will expand to the variables stores in the ``<ID>`` configuration and thus add them as command arguments in place.
``@noconfig``
    Tells to not expand to the variables stores in the configuration.

By default, a command argument is considered to have implicitly ``@config`` set as the first argument.
Thus, without specifying anything, the global configuration is automatically expanded before any other arguments.
Setting explicitly ``@noconfig`` will avoid this implicit ``@config`` to be present and expands.


Specific action variable unwrapping
"""""""""""""""""""""""""""""""""""""""

If in the list of the arguments, one variable has the prefix ``<ACTION>.variable``, then the action name ``<ACTION>`` is discarded and the variable name is transformed into ``variable``.
That permits to stores some variable in a configuration that will operate only on some specific actions.

..
    Tree Configuration
    ------------------

    A configuration (by extension an action command's arguments) is always a tree.
    The dot ``.`` delimiter of a variable name acts as an edge delimiter.

    Considering the configuration::

        person.name="Alice"
        person.age=20

    it consists on a tree of 4 nodes and 3 edges:
    ``person(name="Alice", age=20)``.

    Every node can have a value.
    For instance::   
        
        person="whatever"
        person.name="Alice"
        person.age=20

    corresponds to the tree ``person="whatever"(name="Alice", age=20)``.

    A variable can refer to any level of the configuration tree.
    Considering the previous example::

        variable=person
        an_age=person.age

    will assign the sub tree ``(name="Alice", age=20)`` to the variable ``variable``