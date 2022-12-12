Welcome to the Solis-XY wiki!

# GUI flowchart


```mermaid
    graph TD
    subgraph M[main screen]
        M.MAIN[mainScene.py]
        M.MAIN-->M.SS[setSwitcher.py]
        M.MAIN-->M.SM[sessionManager.py]
        M.MAIN-->M.RM[referenceManager.py]
    end
    subgraph LCS[Load/Create a session]
        LCS.SL[sessionLoader.py]
    end
    subgraph PREC[Point recording]
        PREC.MAIN[pointRecord.py]
        PREC.DISPLAY[pointDisplay.py]
        PREC.SLOC[setLoc.py]
        PREC.SWITCH{Recording method\nswitcher}
        PREC.LINE[lineRecord.py]
        PREC.MANUAL[manualRecord.py]
        PREC.RECT[rectangleRecord.py]
        PREC.MAIN-->PREC.DISPLAY & PREC.SLOC & PREC.SWITCH
        PREC.SWITCH-->PREC.LINE & PREC.MANUAL & PREC.RECT
    end
    subgraph ANCHORS[Anchor setting]
        ANCHORS.AN[anchors.py]
    end
    subgraph MAINSWITCH[Scene switch]
        LCS-.->M
        M.SS<-.->PREC & ANCHORS
    end
    GUI[GUI]
    CONN[connection.py]
    GUI-->MAINSWITCH & CONN
```
```