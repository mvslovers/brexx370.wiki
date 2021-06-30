- [x] implement FSS automatic update feature
- [x] implement `ENQ()`and `DEQ()` functions - handle MVS enqueues
- [x] implement `ADDRESS ISPEXEC` 
- [x] implement `PUTSMF(rty, data)` function - write raw data to sms record *needs authorization*
- [x] implement `CONSOLE(cmd)` function      - executes console commands *needs authorization*
- [x] implement `MTT()` function             - read master trace table *needs authorization*
- [x] implement `OUTTRAP()` function
- [x] implement `RACCHECK(class, profile, attribute)` 
- [x] implement `SYSVAR(SYSRACF)` and `SYSVAR(SYSRAKF)` 
- [x] implement `SYSVAR(SYSNODE)`
- [x] implement `SYSVAR(SYSAUTH)` 
- [x] implement `SYSVAR(SYSCP)`
- [x] implement `SYSVAR(SYSCPLVL)`
- [x] implement `MVSVAR(CPU)`
- [x] implement `MVSVAR(CPUS)`
- [x] implement `MVSVAR(SYSOPSYS)`
- [x] implement `MVSVAR(SYSNJVER)`
- [x] implement `ÌMPORT(FQDSN)` function - explicit import procedure from a full qualified dataset name

- [ ] implement writing SMF type 242 records and start & end of BREXX 
        <br>start: TIME('L'); USERID; EXECNAME; 
        <br>end:   TIME('L'); USERID; EXECNAME; INSTRUCTION COUNT;   
- [ ] implement `ADDRESS COMMAND "CP ...`, to interact with the underlying CP (VM/CP or HERCULES) *needs authorization*
      <br> - protect systemCP with RAKF FACILITY BRXCPAUTH READ
      <br> + DOCU: HERCULES OPTIONS 
+ [ ] DOKU MVSVAR (CP STUFF)  
- [ ] check functions needed to be protected
+ [ ] change build process to ship authorized version only

eventually

- [ ] implement `ADDRESS CONSOLE`, to interact with the MVS console
      <br> - use `CONSOLE()` function as base for this implementation
      <br> - protect this functionality via RAKF FACILITY BRXCONSAUTH READ
- [ ] rework of mtt/fss automatic update to use ECB
- [ ] collect all new functions / variables to be documented
- [ ] change build process; ideas: xmi vs aws; build from git; missing build steps (research);

