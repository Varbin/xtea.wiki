XTEA 0.2.1 Documentation
==================

This is the documentation for xtea 0.2.1.

_function_ **new**(key, **kwargs):

    Constructor for an "XTEACipher" object
 - _key_ - a **string**, must have a length of 8 (128-bits)
 - _Optional parameters:_
  - _MODE_ - **int**, must be one of the following:
   - 1 (ECB)
   - 2 (CBC)
   - 3 (CFB) - Not supported yet
   - 4 (OFB)
   - 5 (PGP) - Not supported
   - 6 (CTR) - Buggy
 - _IV_ - **string**, must have a length of one block (8), needed with CBC and CFB, optional with OFB, if not given in CBC/CFB, raises a value error
 - _counter_ - **callable function/object**, the counter function for CTR, must return a **number**

``Warning: This will be changed in the future, the counter can return a number or a string than``
