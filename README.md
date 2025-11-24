# Triple-DES-Encryption
A python module implementing Triple DES, including block cipher modes ECB, CBC, and OFB. 

## Usage
Download the `triple_des.py` file: 
```bash
git clone https://github.com/gmcgehee/Triple-DES-Encryption.git
```

Place `triple_des.py` in the desired directory. Use with
```python
from triple_des import TDES
```
Create a Triple DES encryption object:
```python
tdes = TDES(mode: str='ECB', iv: bytes=None)
```
Choose from block cipher modes ECB, CBC, and OFB. Both `key` and `iv` are 64-bit bytestrings.
