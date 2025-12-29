Block
=====

.. highlight:: c

:program:`block` defines a reusable sequence of commands.

The block can then be called with :doc:`include`.
The commands inside the block can use some unexistant variables that will be defined later within the include call.

Synopsis
--------

::

    block <ID>
        <COMMANDS>
    block end


Arguments
---------
:program:`generate area`

.. option:: <ID>

    An expression resulting in a string to identify the block.

.. option:: <COMMANDS>

    Sequence of action commands of the block.