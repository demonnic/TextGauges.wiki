Welcome to the TextGauges wiki!
For now, here's a picture example!
[[images/TextGaugeExamples.png]]

The code section from the example picture (minus the echos):
```lua
local tg = TextGauge:new()
cecho(tg:setValue(50) .. "\n")
tg:setWidth(40)
cecho(tg:setValue(50) .. "\n")
cecho(tg:setValue(100) .. "\n")
cecho(tg:setValue(60).."\n")]] .. "\n")
tg:setFillCharacter("$")
tg:setFillColor("dark_green")
cecho(tg:setValue(60).."\n")
cecho(tg:setValue(60).."\n")]] .. "\n")
tg:setEmptyCharacter("=")
tg:setEmptyColor("yellow")
cecho(tg:setValue(60).."\n")
cecho(tg:setValue(23).."\n")]] .."\n")
tg:setPercentColor("cornflower_blue")
tg:setPercentSymbolColor("purple")
cecho(tg:setValue(23).."\n")
cecho(tg:setValue(12).."\n")]] .. "\n")
tg:disableShowPercent()
tg:disableShowPercentSymbol()
cecho(tg:setValue(12).."\n")
local tg2 = TextGauge:new({
  width = 40,
  fillCharacter = "$",
  fillColor = "dark_green",
  emptyCharacter = "=",
  emptyColor = "yellow",
  percentColor = "cornflower_blue",
  percentSymbolColor = "purple",
  showPercent = false,
  showPercentSymbol = false,
})
cecho(tg2:setValue(39).."\n")
```