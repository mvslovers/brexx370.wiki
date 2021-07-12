### DONE

- [x] FSS automatic update feature
- [x] `ADDRESS ISPEXEC`  - interface to Wally´s ISPF 
- [x] `ENQ()`, `DEQ()`   - handle MVS enqueues
- [x] `PUTSMF()`         - write raw data to sms record -- **_rakf protected_**
- [x] `CONSOLE()`        - executes console commands    -- **_rakf protected_**
- [x] `MTT()`            - read master trace table      -- **_rakf protected_**
- [x] `OUTTRAP()`        - capture output from tso
- [x] `RACCHECK()`       - check RAKF profiles 
- [x] `ÌMPORT(FQDSN)`    - explicit import procedure from a full qualified dataset name
- [x] `SYSVAR(SYSRACF)`  - check if RAKF available
- [x] `SYSVAR(SYSRAKF)`  - check if RAKF available
- [x] `SYSVAR(SYSNODE)`  - NJE node id
- [x] `SYSVAR(SYSAUTH)`  - check if authorized
- [x] `SYSVAR(SYSCP)`    - check CP name
- [x] `SYSVAR(SYSCPLVL)` - check CP level
- [x] `MVSVAR(CPU)`      - check CPU type
- [x] `MVSVAR(CPUS)`     - check number of CPUs
- [x] `MVSVAR(SYSOPSYS)` - check OS level
- [x] `MVSVAR(SYSNJVER)` - check NJE level

### TODO
- [ ] implement internal RAKF check that is using env->flag4, to avoid messing console messages
- [ ] implement writing SMF type 242 records and start & end of BREXX 
        <br>start: TIME('L'); USERID; EXECNAME; 
        <br>end:   TIME('L'); USERID; EXECNAME; INSTRUCTION COUNT;   
- [ ] implement `ADDRESS COMMAND "CP ...`, to interact with the underlying CP (VM/CP or HERCULES) -- **_rakf protected_**
      <br> - protect systemCP with RAKF FACILITY BRXCPAUTH READ
      <br> + DOCU: HERCULES OPTIONS 
+ [ ] DOKU MVSVAR (CP STUFF)  
- [ ] check functions needed to be protected
+ [ ] change build process to ship authorized version only

### OPEN MINDED

- [ ] change `CONSOLE()` to `ADDRESS CONSOLE`
- [ ] change build process; ideas: xmi vs aws; build from git; missing build steps (research);
- [ ] rework of mtt/fss automatic update to use ECB
