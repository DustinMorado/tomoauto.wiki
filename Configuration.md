#Configuring tomoauto
A lot of the power in tomoauto comes from being able to write and apply local configurations to tilt-series processing. This allows you to tune processing to specific data sets while still maintaining a set pipeline required for batch automation.

Lua excels in this regard because the main data structure in Lua is the table object and by itself can be easily used as a self-describing data object. Settings for each program used in tomoauto is contained in a Lua table in a file within `$TOMOAUTOROOT/lib/lua/5.3/tomoauto/settings/<command>.lua`, with the following form using `xfproduct` from IMOD as an example. 

##### $TOMOAUTOROOT/lib/lua/5.3/tomoauto/settings/xfproduct.lua    
```lua
local config = require('tomoauto.config') -- We need to access the functions in the tomoauto config module

local xfproduct = { -- Lua table object
  Name = 'TOMOAUTO{basename}_xfproduct.com' -- TOMOAUTO{basename} will be replaced with tilt series basename
  Log  = 'TOMOAUTO{basename}_xfproduct.log'
      
  'CommandLine', -- Table entries without a defined key are indexed numerically from 1
  CommandLine = { -- Another Lua table object defining this option. Command line is how we run the script.
    use = true, -- We will use this option (always true for CommandLine!)
    value = '$xfproduct -StandardInput' -- The value to be used for the option, here tells IMOD to read the file
  }

  'InputFile1', -- We use long form option values for all IMOD commands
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
    use = false, -- We don't use this option by default so it's set to false
    value = nil  -- We don't have a good default value for this option so we just leave it set to nil (empty)
  },
 
  'OneXformToMultiply',
  OneXformToMultiply = {
    use = false,
    value = nil
  },
} -- End of our configuration table for xfproduct

-- We let our configuration access functions from the IMOD class within the tomoauto config module.
setmetatable(xfproduct, { __index = config.IMOD })
```

Every command used in tomoauto has a similar table in a similar file, and great care was taken to make sure every option was included. 

## Using local configurations
If we wanted use the `OneXformToMultiply` option in `xfproduct`, but didn't want the option to be used in the global default we can use a local configuration file to apply the changes specifically to our dataset by creating the following local configuration file.

##### ./local_configuration.lua
```lua
xfproduct = { OneXformToMultiply = { use = true, value = 2 } } -- Whitespace is not important in Lua
newstack  = { BinByFactor    = { use = true, value = 2 }, -- We can specify options for multiple commands
              FloatDensities = { use = true, value = 2 } }
```
and then we can have these options take effect in tomoauto using the local configuration option.
```
tomoauto --local-configuration ./local_configuration.lua <tiltseries filename> <fiducial diameter in nm>
```
