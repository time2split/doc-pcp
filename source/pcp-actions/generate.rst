Generate
========

:program:`generate` is an action that produces some C code depending on the next C element to read.

If the C element to read after the command is a function declaration or definition then the generate action can use it to produce a function prototype or another function definition.
This C element to read is called *the subject* of the command.


Synopsis
--------

.. highlight:: c

::

    generate <WHAT> [ARGUMENTS]


Arguments
---------

:program:`generate`

.. option:: <WHAT>

    ``code="..."``
        Produces exactly the content of its string.
    ``function``
        Produces a function definition according to the next C function definition in the source code.
    ``prototype``
        Produces a function prototype according to the next function definition or prototype in the source code.


.. option:: add

    Add some C specifiers to the produced prototype/function.

.. option:: drop

    Remove some existing C specifiers to the produced prototype/function.

.. option:: tags

    Add some tags to the produced code.

    Tags permit to filter the code to be copied on a :doc:`target's area<generate_area>`.
    A generate command add automatically some default tags according to the subject type and the type of `<WHAT>` to produce (see :ref:`action-generate-tagging`).
    
.. option:: targets

    The targets are the paths to the files where the produced code must be copied.
    A target must define (at least) :doc:`an area<generate_area>` where the produced code is allowed to be copied.

    A specialized version ``targets.<WHAT>`` may be defined which has the precedence over ``targets``.
    It may be usefull to :doc:`configure <config>` the targets externally for multiple commands according to `<WHAT>` to generate.

.. option:: name.format

    (Default to ``"${name.prefix}${name.base}${name.suffix}"``)

    The name to use for the produced function/prototype.

    The default value uses 3 variables.
    Both ``name.(prefix|suffix)`` are usefull to set fastly a prefix/suffix to the produced function declaration/definition.


.. _action-generate-tagging:

Pre-defined variable
--------------------

``name.base``
    (only for ``<WHAT>=function|prototype``)

    The name of the function subject.

TODO: complete (specifiers, other??)

Tagging
-------

Some tags will be automatically added to the code produced by one generate command depending on the subject and the code to generate.

``from.function``
    The subject is a function definition or declaration.
``from.declaration``
    The subject is a declaration of function (or variable for the future).
``from.definition``
    The subject is a definition of function (or variable for the future).
``prototype``
    The code to produce is a prototype.
``function``
    The code to produce is a function definition.
``code``
    The code to produce is some arbitrary code within the ``code`` argument.
``generate.remains``
    When processing a target file to copy the produced code, this tag is set until the code is copied into an area of the target.
