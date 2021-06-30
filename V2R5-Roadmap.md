The focus in this version is on maintenance and bug fixing. Nevertheless, we will also implement one or two new features. Feel free to bring in your own wishes and ideas. Just create an issue for it.



- [x] implement FSS automatic update feature
- [x] implement new `ENQ()`and `DEQ()` functions, to handle MVS enqueues
- [x] implement `ADDRESS ISPEXEC` 
- [ ] implement writing SMF type 242 records and start & end of BREXX
- [ ] implement new `PUTSMF()` function, to provide a raw sms writing function
- [ ] implement new `MTT()` function - read master trace table
- [ ] implement `ADDRESS CONSOLE`, to interact with the MVS console
- [ ] implement `ADDRESS COMMAND "CP ...`, to interact with the underlying CP (VM/CP or HERCULES)
- [ ] implement `OUTTRAP()` function 
- [ ] support for calling full qualified rexx functions in your script. e.g. `CALL 'HLQ.REXX.PS'` or `CALL 'HLQ.REXX.PO(MEMBER)'`

- [ ] rework of mtt/fss automatic update to use ECB
- [ ] rework of `RAC*()` functions
      - removing `RACLOGIN()` and `RACSTATUS` (should be replaced by `SYSVAR(SYSRACF)`


