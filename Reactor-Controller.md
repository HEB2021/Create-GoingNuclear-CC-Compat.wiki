# The Reactor Controller
Setting up a reactor controller peripheral you can do,<br>
```lua
local reactor = peripheral.find("reactor_controller")
```
or for a computer where you want to control multiple you can specify the ID directly.<br>
```lua
local reactor_0 = peripheral.find("reactor_controller_0")
local reactor_1 = peripheral.find("reactor_controller_1")
```
<br>

These are the new functions we have exposed for use with CC:Tweaked when connecting to a reactor controller block.<br>
Most if not all of these functions won't have descriptions about what they do as they do exactly what they are called. e.g getkEff gets the kEff value that can be found somewhere in the Control Desk Block.

## Get information functions
getAxialOffset -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local axialOffset = reactor.getAxialOffset()
```
getAxialPower -- returns table containing 8 numbers
```lua
local reactor = peripheral.find("reactor_controller")

local axialPower = reactor.getAxialPower()
```
getBeta -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local beta = reactor.getBeta()
```
getBoron -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local boron = reactor.getBoron()
```
getColdLegTemp -- returns number (degrees celcius)
```lua
local reactor = peripheral.find("reactor_controller")

local coldLegTemp = reactor.getColdLegTemp()
```
getContainment -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local containment = reactor.getContainment()
```
getCoolantTankLevel -- returns number (mB) (this is the amount of water in the cold leg intake block itself)
```lua
local reactor = peripheral.find("reactor_controller")

local coolantTankLevel = reactor.getCoolantTankLevel()
```
getCoreMap -- returns 2d table matching dimensions of the reactor interior
```lua
local reactor = peripheral.find("reactor_controller")

local coreMap = reactor.getCoreMap()
```
getDecayHeat -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local decayHeat = reactor.getDecayHeat()
```
getDecayHeatAfterShutdown -- returns number -- takes an number value of the amount of hours you wish to calculate
```lua
local reactor = peripheral.find("reactor_controller")
local hours = 1
local decayHeatAfterShutdown = reactor.getDecayHeatAfterShutdown(hours)
```
getDNBR -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local DNBR = reactor.getDNBR()
```
getElectric -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local electric = reactor.getElectric()
```
getEnrichment -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local enrichment = reactor.getEnrichment()
```
getFlux -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local flux = reactor.getFlux()
```
getFuelLevel -- returns number (mB) -- the amount of fuel inside the reactor
```lua
local reactor = peripheral.find("reactor_controller")

local fuellevel = reactor.getFuelLevel()
```
getFuelTankLevel -- returns number (mb) -- the amount of fuel in the reactor fuel intake port
```lua
local reactor = peripheral.find("reactor_controller")

local tankfuellevel = reactor.getFuelTankLevel()
```
getHeatSink -- returns string -- either "legacy" or "steam line"
```lua
local reactor = peripheral.find("reactor_controller")

local heatsink = reactor.getHeatSink()
```
getHotLegTemp -- returns number (degrees celcius)
```lua
local reactor = peripheral.find("reactor_controller")

local hotlegtemp = reactor.getHotLegTemp()
```
getINES -- returns number (same number as the INES in control desk)
```lua
local reactor = peripheral.find("reactor_controller")

local INES = reactor.getINES()
```
getInsertion -- returns number (rod insertion, 100% all in, 0% all out)
```lua
local reactor = peripheral.find("reactor_controller")

local insertion = reactor.getInsertion()
```
getIodine -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local iodine = reactor.getIodine()
```
getkEff -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local kEff = reactor.getkEff()
```
getLambda -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local lambda = reactor.getLambda()
```
getLeakage -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local leakage = reactor.getLeakage()
```
getMaxClad -- returns number
```lua
local reactor = peripheral.find("reactor_controller")

local cladTemp = reactor.getMaxClad()
```
getMaxFuel -- returns number 
```lua
local reactor = peripheral.find("reactor_controller")

local fuelTemp = reactor.getMaxFuel()
```
