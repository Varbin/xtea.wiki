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
