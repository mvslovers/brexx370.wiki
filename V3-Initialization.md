# IRXINIT - Initialize a language processor environment

## IRXINIT R1 parameter list
1.  Function                      _8 characters_ 
2.  Parameter Module              _8 characters_
          and/or
3.  In-storage parameter list     _address_ 
4.  User field                    _address_
5.  Reserved                      _address, must be 0_
6.  Environment block             _address, output_
    - also in R0
7.  Reason code                   _fullword, output_
8.  Extended parameter list       _address, optional_
    - Storage workarea; by default system obtained
    - Generally 3 pages (12K) of storage is needed for the storage workarea for normal
      exec processing, for each level of exec nesting
9.  Return code                   _fullword, output, optional_
10. TSO ECT                       _address, optional_
    - Only for initializing TSO integrated environment

## parameter module tables

* IRXPARMS (non TSO)
* IRXTSPRM (TSO)
* IRXISPRM (ISPF)

## IRXINIT functions

* INITENVB  - initialize an environment
* FINDENVB  - find the current environment
* CHECKENVB - validate a given address is an environment

