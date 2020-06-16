vigem_alloc
===========

Allocates an object representing a driver connection.

Definition
----------

>     VIGEM_API PVIGEM_CLIENT vigem_alloc(void);

Parameters
----------

None.

Return value
------------

Returns a new opaque object representing a driver connection if successful; otherwise, returns NULL.

Error codes
-----------

NULL is returned, if the system can't provide the required memory.

Remarks
-------

`vigem_alloc` allocates and initializes an opaque object required to connect to a compatible bus driver. Call [`vigem_free`](vigem_free.md) on the returned object when no longer required.

Related Samples
---------------

To be filled...
