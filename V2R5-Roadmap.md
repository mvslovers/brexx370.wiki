The focus in this version is on maintenance and bug fixing. Nevertheless, we will also implement one or two new features. Feel free to bring in your own wishes and ideas. Just create an issue for it.



- [x] implement FSS automatic update feature
- [x] implement new `ENQ()`and `DEQ()` functions, to handle MVS enqueues
- [x] implement `ADDRESS ISPEXEC` 
- [x] implement new `PUTSMF(RTY,DATA)` function, to provide a raw sms writing function
- [x] implement new `MTT()` function - read master trace table
- [x] implement `OUTTRAP()` function
- [ ] implement writing SMF type 242 records and start & end of BREXX 
      <br>welcher Inhalt: 
        <br>start: Zeit (TIME('L')); USERID; EXECNAME; 
        <br>end:   Zeit (TIME('L')); USERID; EXECNAME; INSTRUCTION COUNT;   
- [ ] implement `ADDRESS COMMAND "CP ...`, to interact with the underlying CP (VM/CP or HERCULES)
      <br> - protect systemCP with RAKF FACILITY BRXCPAUTH READ
      <br> + DOCU: HERCULES OPTIONS 
+ [ ] DOKU MVSVAR (CP STUFF)  
- [ ] rework of `RAC*()` functions
      <br> - removing `RACLOGIN()` and `RACSTATUS` (should be replaced by `SYSVAR(SYSRACF)`
      <br> - completing `RACCHECK(CLASS,NAME,TYPE)`
- [ ] check functions needed to be protected
+ [ ] change build process to ship authorized version only

eventually

- [ ] implement `ADDRESS CONSOLE`, to interact with the MVS console
      <br> - use `CONSOLE()` function as base for this implementation
      <br> - protect this functionality via RAKF FACILITY BRXCONSAUTH READ
- [ ] support for calling full qualified rexx functions in your script. e.g. `CALL 'HLQ.REXX.PS'` or `CALL 'HLQ.REXX.PO(MEMBER)'`
      <br> - `EXEC`
- [ ] rework of mtt/fss automatic update to use ECB
- [ ] collect all new functions / variables to be documented
- [ ] change build process; ideas: xmi vs aws; build from git; missing build steps (research);

