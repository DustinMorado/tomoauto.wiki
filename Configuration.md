#Configuring tomoauto
A lot of the power in tomoauto comes from being able to write and apply local configurations to tilt-series processing. This allows you to tune processing to specific data sets while still maintaining a set pipeline required for batch automation.

Lua excels in this regard because the main data structure in Lua is the table object and by itself can be easily used as a self-describing data object. Settings for each program used in tomoauto is contained in a Lua table in a file within `$TOMOAUTOROOT/lib/lua/5.3/tomoauto/settings/<command>.lua`, with the following form using `xfproduct` from IMOD as an example. 

##### $TOMOAUTOROOT/lib/lua/5.3/tomoauto/settings/xfproduct.lua    
```lua
-- We need to access the functions in the tomoauto config module
local config = require('tomoauto.config') 

-- This is the form of a Lua table object
local xfproduct = {
  -- TOMOAUTO{basename} will be replaced with tilt series basename
  -- e.g. For tiltseries_0001.st --> tiltseries_0001_xfproduct.com
  Name = 'TOMOAUTO{basename}_xfproduct.com'
  Log  = 'TOMOAUTO{basename}_xfproduct.log'
      
  -- Table entries without an explicit key are indexed numerically from 1
  'CommandLine',

  -- Tables can be nested and so we use another table for options.
  CommandLine = {
    -- We set use to true to state that we want to use the option
    use = true,
    -- We set value as the argument to the option.
    value = '$xfproduct -StandardInput'
  }

  -- All options are the IMOD long form for best readability
  'InputFile1',
  InputFile1 = {
    use = true,
    value = TOMOAUTO{basename}.prexg
  },
 
  'InputFile2',
  InputFile2 = {      
    use = true,
    value = TOMOAUTO{basename}.tltxf
  },
 
  'OutputFile',
  OutputFile = {
    use = true,
    value = TOMOAUTO{basename}_fid.xf
  },
 
  'ScaleShifts',
  ScaleShifts = {
    -- We don't use this option by default so use is set to false
    use = false,
    value = nil
  },
 
  'OneXformToMultiply',
  OneXformToMultiply = {
    use = false,
    value = nil
  },
}
-- End of our configuration table for xfproduct

-- We let our configuration access functions from the
-- IMOD class within the tomoauto config module.
setmetatable(xfproduct, { __index = config.IMOD })
```

Every command used in tomoauto has a similar table in a similar file, and great care was taken to make sure every option was included. 

## Using local configurations
If we wanted use the `OneXformToMultiply` option in `xfproduct`, but didn't want the option to be used in the global default we can use a local configuration file to apply the changes specifically to our dataset by creating the following local configuration file.

##### ./local_configuration.lua
```lua
-- Whitespace is not important in Lua
xfproduct = { OneXformToMultiply = { use = true, value = 2 } }

-- We can specify options for multiple commands
newstack  = { BinByFactor    = { use = true, value = 2 },
              FloatDensities = { use = true, value = 2 } }
```
and then we can have these options take effect in tomoauto using the local configuration option.
```
tomoauto --local-configuration=./local_configuration.lua \
    <tiltseries filename> <fiducial diameter in nm>
```
