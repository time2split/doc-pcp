Generate area
=============

.. highlight:: c

:program:`generate area` is an action that defines an area where the produced code from some :doc:`generate` action commands can be copied to.

When a :doc:`generate command </pcp-actions/generate>` have as a target a file containing an area then its produced code can be copied in this area. 

Synopsis
--------

::

    generate area [FILTER]


Arguments
---------

:program:`generate area`

.. option:: [FILTER]

    A boolean :doc:`pcp expression</man/expression_language>` on the produced code that determines if the generated code of one :doc:`generate command </pcp-actions/generate>` can be copied.

    Without a filter all the produced code for this target will be copied.

Examples
--------


Considering a file ``file.c`` which contains::

    // file.c

    // Configure the targets for all the generate commands of the file
    #pragma pcp config generate.targets="file.h"

    #pragma pcp generate code="char foo;"
    #pragma pcp generate prototype
    int zero(void){ return 0; }

and a file ``file.h``::

    // file.h
    #pragma pcp generate area

The produced code from ``file.c`` will be copied after the area of the file ``file.h``::

    // file.h
    #pragma pcp generate area
    #pragma pcp generate begin mtime=1766885279 src="file.c"
    // 2025-12-28T01:27:59+00:00
    char foo;
    int zero(void);
    #pragma pcp generate end

It is enclosed between a begin/end block with metadata.
The begin/end block can be removed at any time (:doc:`pcp clean </cli-ref/pcp>`) to retrieve the initial content of the file.
Metadata are used to keep track of changes between multiple generations.


An area can also filter the produced code to copy::

    #pragma pcp generate area (tags:"from.function")
    #pragma pcp generate begin mtime=1766885279 src="file.c"
    // 2025-12-28T01:27:59+00:00
    int zero(void);
    #pragma pcp generate end

    // Remaining uncopied code will be copied hereafter
    #pragma pcp generate area (tags:"generate.remains")
    #pragma pcp generate begin mtime=1766885279 src="file.c"
    // 2025-12-28T01:27:59+00:00
    char foo;
    #pragma pcp generate end


