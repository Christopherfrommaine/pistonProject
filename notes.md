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

-- POST-REVERT --

optOb=True(0), newCustomExtensions=True, newCustomFiles=False, rmWithK=True
    Started Closing...
    Started Opening-pre...
    Failed at 12!

    I think I found a stupid error. Retrying...

    Started Closing...
    Started Opening-pre...
    Started Opening-mid...
    Started Opening-post...
    # Sucuess!





