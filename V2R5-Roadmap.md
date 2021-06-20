The focus in this version is on maintenance and bug fixing. Nevertheless, we will also implement one or two new features. Feel free to bring in your own wishes and ideas. Just create an issue for it.


- [ ] implement new `MTT()` function - read master trace table
- [x] implement FSS automatic update feature
- [ ] reworking mtt/fss automatic update to use ECB
- [ ] reworking `RAC*()` functions
- [ ] implement `ADDRESS CONSOLE`, to interact with the MVS console
- [ ] implement `ADDRESS COMMAND "CP ...`, to interact with the underlying CP (VM/CP or HERCULES)
- [ ] implement `OUTTRAP()` function 
- [x] implement new `ENQ()`and `DEQ()` functions, to handle MVS enqueues
- [x] support for `ADDRESS ISPEXEC` 
- [ ] support for calling full qualified rexx functions in your script. e.g. `CALL 'HLQ.REXX.PS'` or `CALL 'HLQ.REXX.PO(MEMBER)'`



