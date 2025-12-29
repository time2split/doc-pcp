Existing variables
==================

A variable refers to a name associated with its value, it is a part of the :doc:`expression_language`.

Some variables always exists in the context of an action command.
They can be used to define the effective arguments of a command.

``@config`` or ``@config@``
    The topmost `configuration<configuration>` variable.

``@process.file``
    The system file path of the current processed file.

``@process.file.name``
    The file name of the current processed file.

``@process.file.basename``
    The base name (name without the file extension) of the current processed file before the first dot ``.`` encoutered in the file name.

``@process.file.suffix``
    The file extension of the current processed file after the first dot ``.`` encoutered in the name.

``@process.file.dir``
    The system path of the directory containing the current processed file.