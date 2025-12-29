PCP Expression language
=======================

PCP defines a simple expression language to define the effective arguments of an `action command<actions>` or the input arguments of the CLI program.


Literal values
--------------

Integer
^^^^^^^

A simple integer value expressed in the decimal base system.
 
String
^^^^^^
.. highlight:: python

A string of characters expressed beetween simple or double quotes.
The used quotes can be escaped inside the string with the anti-slash character ``\``.
::

    "Double quoted"
    'Simple quoted'
    'It\'s escaped'

.. Boolean
.. ^^^^^^^

.. The classic true or false value, results only of another expression.

.. .. note::

..     `true` and `false` may become two variable corresponding to their respective value in the future.
..     For now express directly a boolean value not seems usefull in `pcp`.
..     Nonetheless, it is always possible using a boolean operator to express true with ``!!1`` and false with ``!!0``.

Array
^^^^^

An array of value of different types.
::

    [0, "hello", -5]


Operations
----------

Unary operators
^^^^^^^^^^^^^^^

``!``
    The boolean `not` operator.

Binary operators
^^^^^^^^^^^^^^^^

``&&``
    The boolean `and` operator.
``||``
    The boolean `or` operator.
``:``
    The set `contains` operator.
    Return true if the values of the left expression contains all the values of the right expression.
    ::

        1:1           // true
        [0,1,2]:1     // true
        [0,1,2]:[2,0] // true

.. ``|``
..     Filter operator.
..     TODO...


Sub-expression
^^^^^^^^^^^^^^

``(...)``
    Parentheses delimit a sub-expression and can be used to force the precedence of operators.
    ::

        result=(a || b) && c
``${...}``
    A sub-expression inside a literal string value.
    ::

        string="Hello ${name}, timestamp is ${time()}"

Calling a function
^^^^^^^^^^^^^^^^^^

Any php function is a valid expression.
::

    is_valid=fnmatch("*.h", @process.file.name)

(see :doc:`/man/variables`)

.. _EL-var:

Variables
---------

Variables are needed in the context of writing arguments for an :doc:`/pcp-actions/actions` or for the :doc:`/cli-ref/pcp` CLI program.

.. _EL-var-assign:

Variable assignment
^^^^^^^^^^^^^^^^^^^

``=``
    The simple assignment, it assigns one value to a variable overriding any existing value.
``:``
    The inclusion assigment, it appends some values into a variable without overriden the existing values.
(no operator)
    In the context of waiting for an assignment, like an argument reading, it is possible to not use any assignment operator.
    For instance, the `action command<actions>` ``generate prototype`` is equivalent to set the argument ``prototype`` to ``true``.

Considering an assignation ``variable=value``, ``variable:value`` or simply ``variable`` then
`variable` must be a literal variable name or an expression resulting into a variable name (string) and
`value` must be an expression.

.. note::
    A literal variable name is a variable written directly into an expression.
    The allowed characters are alphanumerics, ``@``, ``_``, ``.``, and the very first character cannot be a number.


::
    
    present       // Defines present=true
    aname="hello"
    (aname)=15    // Defines hello=15 (parenthesis defines a sub-expression)
    value=hello   // Defines value=15

Inclusion assigment
"""""""""""""""""""

The ``:`` assignment works at a set level.
Its purpose is to include one or more values into an existing set of values (the variable).
It is implemented considering an *array* as the set of values.

Considering an assigment ``variable:value``, then the assignment does the following:

* If *variable* does not exists then do ``variable=value``.
* If *variable* already exists then do:

    #. If *value* is not an array then `cast it as an array <https://www.php.net/manual/en/language.types.array.php#language.types.array.casting>`__.
    #. If *variable* is not an array then do ``variable=[variable]``.
    #. Append the contents of *value* into *variable*.
