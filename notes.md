optOb=True, newCustomExtensions=True, newCustomFiles=False, rmWithK=True
    failed during opening (at around block 9?)

optOb=False, newCustomExtensions=False, newCustomFiles=False, rmWithK=False
    WORKED!

optOb=True(1), newCustomExtensions=False, newCustomFiles=False, rmWithK=True
    WORKED!

optOb=True(0), newCustomExtensions=False, newCustomFiles=True, rmWithK=True
    failed during closing

optOb=True(0), newCustomExtensions=True, newCustomFiles=False, rmWithK=True
    Worked!

    Now... doubts are being cast.
    In particular, I think that the custom opening on 7 needs one more postpending 8

    i.e. the last line is currently:
    `8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8`
    But I think it should be:
    `8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8`

    Testing again... (144666 moves)

    Yea definitly doesnt work, lets try with adding eight... (STILL 144666 moves?????)

    Okay I'm removing the 7th piston opening because I dont trust it (145260 moves)

    Testing... 


Coming back to this after a while. Running the following:
    - No 7th piston custom file in opening
    - Up to 7th piston matching in algorithm
    - optOb=True(0)
    - passes: rmCommonNoK, rmCommon
    - see the git push "coming back near christmas"
    That is,
optOb=True(0), newCustomExtensions=?, newCustomFiles=True, rmWithK=True
    Didnt work! Failed during opening

optOb=True(0), manualOpt=True, customExtensions=?, rmWithK=False
    didnt work

optOb=True(0), manualOpt=False, customExtensions=?, rmWithK=True
    didnt work too

optOb=True(0), manualOpt=True, customExtensions=?, rmWithK=False
    

