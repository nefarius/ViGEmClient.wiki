vigem_free
==========

Frees up memory used by the driver connection object.

Definition
----------

>     VIGEM_API void vigem_free(PVIGEM_CLIENT vigem);

Parameters
----------

A previously allocated PVIGEM_CLIENT object to free.

Return value
------------

None.

Error codes
-----------

None.

Remarks
-------

Call `vigem_free` on the object returned by [`vigem_alloc`](vigem_alloc.md) when no longer required.

Related Samples
---------------

To be filled...
