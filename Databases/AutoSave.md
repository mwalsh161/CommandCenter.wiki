# AutoSave

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDatabases/%40AutoSave/AutoSave.m "repo")
```
AUTOSAVE Saves data structures to file system with predefined format.
   Can override file name with the last input in SaveExp
   The PreviousImageViewer will look back through this sessions
       images. Should be robust to crashes (as long as obj.delete
       isn't called)!
         It is a mat file with each image a separate variable in the
         format of a#.
   Behavior with experiment force_save:
       If an experiment module has a public boolean property
       "first_save", when true, AUTOSAVE will make a folder instead of
       a file using formatspec. When false, the last folder created by
       AUTOSAVE will be used and files will still use formatspec
       within this folder.
       If the folder doesn't exist, it will treat as the first_save
       and issue a warning.
       This is not persistent through reloading AUTOSAVE.
       Appends "_\i" if none used in format spec to prevent data loss
       This is not super intelligent.
           Deleting a folder mid experiment results in an error just
             as if you specified an incorrect path.
           Not setting force_save correctly will likely result in an
             error (if module loaded and never saw force_save true) or
             saving to an incorrect folder (the last one it saw
             force_save true).

   formatspec - {Image,Experiment}
       Do not include the file extension.
       \mod will be evaluated before \m
       \date will be evaluated before \d
       Available special characters:
           \mod - module name (with . replaced with _)
           \y - year   (4 digits)
           \m - month  (2 digits)
           \d - day    (2 digits)
           \h - hour   (2 digits), 24 cycle
           \M - minute (2 digits)
           \s - second (2 digits)
           \date - \y_\M_\d
           \time - \h_\m_\s
           \i - integer (will find lowest integer that does not
                exist in directory, starting from 0) NOTE: This is
                evaluated last
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
