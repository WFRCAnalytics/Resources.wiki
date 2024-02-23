# Recalculate Distance

If you find your network has no distance field...

# Errors

## F(168): String variable required

When you get the `F(168): String variable required` error, it can mean that the variable you're trying to assign to is not part of the `li.1` network. So it needs an `lw.` prefix.

**Error:**

```
RUN PGM=NETWORK MSG='Copy SEGID field from One Master Network to Another'

    ;NETWORK 1 IS MOST UP-TO-DATE
    FILEI NETI[1] = 'MasterNet_v901_2024-02-22.net'

    ;NETWORK 2 HAS SOME SEGID EDITS
    FILEI NETI[2] = 'MasterNet_v9 - 2023-1-18.net'

    MERGE RECORD=F

    PHASE=LINKMERGE

    FILEO NETO = 'MasterNet_v901 - 2024-02-23.net'

        ;FROM NETWORK 1
        DISTANCE   = li.1.DISTANCE
        ...
        OP23_50    = li.1.OP23_50
        OP23_32UF  = li.1.OP23_32UF
        OP23_42UF  = li.1.OP23_42UF
        OP23_50UF  = li.1.OP23_50UF
        GIS23_32   = li.1.GIS23_32
        GIS23_42   = li.1.GIS23_42
        GIS23_50   = li.1.GIS23_50
        SEGID_v9   = li.2.SEGID
        **
F(168): String variable required
```

The `lw.` needs to be added before the variable name:

**Working Code:**

```
RUN PGM=NETWORK MSG='Copy SEGID field from One Master Network to Another'

    ;NETWORK 1 IS MOST UP-TO-DATE
    FILEI NETI[1] = 'MasterNet_v901_2024-02-22.net'

    ;NETWORK 2 HAS SOME SEGID EDITS
    FILEI NETI[2] = 'MasterNet_v9 - 2023-1-18.net'

    MERGE RECORD=F

    PHASE=LINKMERGE

    FILEO NETO = 'MasterNet_v901 - 2024-02-23.net'

        ;FROM NETWORK 1
        DISTANCE    = li.1.DISTANCE
        ...
        OP23_50     = li.1.OP23_50
        OP23_32UF   = li.1.OP23_32UF
        OP23_42UF   = li.1.OP23_42UF
        OP23_50UF   = li.1.OP23_50UF
        GIS23_32    = li.1.GIS23_32
        GIS23_42    = li.1.GIS23_42
        GIS23_50    = li.1.GIS23_50
        lw.SEGID_v9 = li.2.SEGID
 
    ENDPHASE

ENDRUN
```