Config
======

:program:`config` assign some variables of the current configuration layer.

Synopsis
--------

.. highlight:: c

::

    config <ARGUMENTS> [ID]


Arguments
---------

:program:`generate area`

.. option:: <ID>

    An expression resulting in a string to identify the configuration key to work with.

    If set then the key ``@config.<ID>`` will be the parent of each variable.

    If not set then the global configuration key ``@config`` will be the parent.

.. option:: <ARGUMENTS>

    The variables to set in the current configuration layer.
