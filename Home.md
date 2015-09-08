#StatsCollection API

This needs to be at the top of your code
```Lua
local statCollection = require("lib.statcollection")
```

And first thing you need to do in your `Activate()` function is: (Note, this can only be run once)
```Lua
statCollection:init({
    modID = "XXXXXXXXXXXXXXXXXXX" --This would be your modID allocated by GetDotaStats
})
```

During GameSetup you will be wanting to store all settings defined during that time period, in a key-values fasion.
This function can be called as many times as you like, but only the last call will matter, and needs to be before pregame. Any calls during pregame or later will do nothing.
```Lua
statCollection:setFlags({
    mode="CTF15",
    winCondition="kill50",
    crazyCouriers=true
})
```