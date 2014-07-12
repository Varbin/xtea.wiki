XTEA documentation
========================

This is the documentation of the encryption part of xtea in python.

----------------------------------------------------
|Content                                           |
----------------------------------------------------
|[1. Functions](#functions)                        |
|[2. The XTEACipher object](#the-xteacipher-object)|
|[3. The CBCMAC object](#the-cbcmac-object)        |
|[4. Helper functions](#helper-functions)          |
|[5. Constants](#constants)                        |
----------------------------------------------------

## Functions

    New in 0.3.0: Added CFB-mode
    New in 0.4.0: Added CMAC
    New in 0.4.0: Added bugless and PEP-like CTR

_function_ **new**(key, **kwargs):

    Constructor for an "XTEACipher" object
 - _key_ - a **string**, must have a length of 8 (128-bits)
 - _Optional parameters:_
  - _MODE_ - **int** or **long**, must be one of the following (default **1**):
    - 1 (ECB)
    - 2 (CBC)
    - 3 (CFB)
    - 5 (OFB)
    - 6 (CTR) - Buggy (you may loose data)
    
    Number 4 is the OpenPGP format, it is not used (see more at [PEP 272](https://python.org/dev/peps/pep-0272/). If 4 is given to the function, a **NotImplementedError** will be raised.
  - _IV_ - **string**, must have a length of one block (8), needed with CBC and CFB, optional with OFB, if not given in CBC/CFB, raises a value error
  - _counter_ - **callable function/object**, the counter function for CTR, must return a _number_ (**int** or **long**) or a **string** (0.4.0+)
  - _endian_ - **on of the strings "@", "=", "<", ">"** or **"!"**, look in the _[struct documentation](https://docs.python.org/2/library/struct.html#byte-order-size-and-alignment)_ for details, (default is **"!"**, its the same as **">"** (network/big endian)).
  - _rounds_ - **int** or **long**, rounds for the cipher; more rounds = more security = more slowness; 2 rounds = 1 cycle


## The XTEACipher object

_class_ **XTEACipher**(object):

    The cipher object

 - block_size = 8

-----------------------------------------------

 _function_ **__init__**(self, key, **kwargs):

  Alternative constructor, same as **__new__**

-----------------------------------------------

 _function_ **encrypt**(self, data):

  Encrpyts _data_. **Modes with initialisation vector will reset, if you recall the function!**
  - _text_ - **string**, the text to encrypt. It must have a fixed size (e.g. a multiple of 8 in length)

-----------------------------------------------
 
 _function_ **decrypt**(self, data):

  Decrypts _data_. **Modes with initialisation vector will reset, if you recall the function!**
  - _text_ - **string**, the text to decrypt. It must have a fixed size (e.g. a multiple of 8 in length)


## Helper functions

_function_ **xor_strings**(s, t):

 Xor to strings together.
 - _s_, _t_ - **strings** with same length

-----------------------------------------------

_function_ **stringToLong**(s):

 Convert a string(with more then an char) into a long.
 - _s_ - **strings**

-----------------------------------------------

_function_ **longToString**(n):

 Convert a long into a string.
 - _n_ - **int** or **long**, not every number works

-----------------------------------------------

_function_ **_test**():

 xtea-module self-test. Example result (CTR **will** fail):

|ECB|CBC|OFB|CTR|
|---|---|---|---|
| 00| 00| 00| 08|

## Constants

    New in 0.3.0: Added PGP-constant

```python
MODE_ECB = 1
MODE_CBC = 2
MODE_CFB = 3
MODE_PGP = 4
MODE_OFB = 5
MODE_CTR = 6

MODE_CCM = 8 # Unofficial


block_size = 64
key_size = 128
```