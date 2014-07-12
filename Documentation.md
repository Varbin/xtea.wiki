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
    
    Number 4 is the OpenPGP format, it is not used (see more at [PEP 272](https://python.org/dev/peps/pep-0272/)). If 4 is given to the function, a **NotImplementedError** will be raised.
  - _IV_ - **string**, must have a length of one block (8), needed with CBC and CFB, optional with OFB, if not  given in CBC/CFB, raises a value error
  - _counter_ - **callable function/object**, the counter function for CTR, must return a _number_ (**int** or **long**) or a **string** (0.4.0+)
  - _endian_ - **one of the strings "@", "=", "<", ">"** or **"!"**, look in the _[struct documentation] (https://docs.python.org/2/library/struct.html#byte-order-size-and-alignment)_ for details, 

(default is **"!"**, it´s the same as **">"** (network/big endian)).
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


## The CBCMAC object

_class_ **CBCMAC**(object):

    A CBCMAC object (cipher-block-chaining massage-authentication-code), based on xtea

 - digest_size = 8
 - block_size = 64
 - name = "xtea-cbcmac"

-----------------------------------------------

_function_ **__init__**(self, key, string="", endian="!"):

  Constructor of a CBCMAC object, same as _CBCMAC.new_

-----------------------------------------------

_staticmethod_ **new**(key, string="", endian="!"):
  
  PEP 452 like constructor (fake module),
  - key - **string**, should be 8 bit in length
  - string - **string**, the content to authenticate (default **""**)
  - endian - **normally one of the strings "@", "=", "<", ">"** or **"!"**, _[struct documentation](https://docs.python.org/2/library/struct.html#byte-order-size-and-alignment)_ for details, 

(default is **"!"**, it´s the same as **">"** (network/big endian)).

-----------------------------------------------

_function_ **update**(self, string):
 
  Add _string_ to the content wich will be authenticated
  
  - string - **string**, additional content

-----------------------------------------------
  
_function_ **copy**(self):
 
  Return a copy (“clone”) of the hash object. This can be used to efficiently compute the digests of data sharing a common initial substring.

-----------------------------------------------
  
_function_ **digest**(self):
 
  Return the digest of the data passed to the _update()_ method so far. This is a bytes object of size digest_size which may contain bytes in the whole range from 0 to 255.

-----------------------------------------------
  
_function_ **update**(self, string):
 
  Like _digest()_ except the digest is returned as a string object of double length, containing only hexadecimal digits. This may be used to exchange the value safely in email or other non-binary 

environments.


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

 xtea-module self-test. The function prints fails and time (250 runs).

## Constants

    New in 0.3.0: Added PGP-constant
    New in 0.4.0: Added CCM-constant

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