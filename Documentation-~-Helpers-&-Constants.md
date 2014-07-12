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