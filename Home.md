All **features** of polor library

Version 1
```html
import 'polor.pashm'

use polor 

# Base attributes
println $Reset + 'Pashmak' + $Reset
println $Bold + 'Pashmak' + $Reset
println $Faint + 'Pashmak' + $Reset
println $Italic + 'Pashmak' + $Reset
println $Underline + 'Pashmak' + $Reset
println $BlinkSlow + 'Pashmak' + $Reset
println $BlinkRapid + 'Pashmak' + $Reset
println $ReverseVideo + 'Pashmak' + $Reset
println $Cancealed + 'Pashmak' + $Reset
println $CrossedOut + 'Pashmak' + $Reset

# Foreground text colors
println $FgBlack + 'Pashmak' + $Reset
println $FgRed + 'Pashmak' + $Reset
println $FgGreen + 'Pashmak' + $Reset
println $FgYellow + 'Pashmak' + $Reset
println $FgBlue + 'Pashmak' + $Reset
println $FgMagenta + 'Pashmak' + $Reset
println $FgCyan + 'Pashmak' + $Reset
println $FgWhite + 'Pashmak' + $Reset

# Foreground Hi-Intensity text colors
println $FgHiBlack + 'Pashmak' + $Reset
println $FgHiRed + 'Pashmak' + $Reset
println $FgHiGreen + 'Pashmak' + $Reset
println $FgHiYellow + 'Pashmak' + $Reset
println $FgHiBlue + 'Pashmak' + $Reset
println $FgHiMagenta + 'Pashmak' + $Reset
println $FgHiCyan + 'Pashmak' + $Reset
println $FgHiWhite + 'Pashmak' + $Reset

# Background text colors
println $BgBlack + 'Pashmak' + $Reset
println $BgRed + 'Pashmak' + $Reset
println $BgGreen + 'Pashmak' + $Reset
println $BgYellow + 'Pashmak' + $Reset
println $BgBlue + 'Pashmak' + $Reset
println $BgMagenta + 'Pashmak' + $Reset
println $BgCyan + 'Pashmak' + $Reset
println $BgWhite + 'Pashmak' + $Reset

# Background Hi-Intensity text colors
println $BgHiBlack + 'Pashmak' + $Reset
println $BgHiRed + 'Pashmak' + $Reset
println $BgHiGreen + 'Pashmak' + $Reset
println $BgHiYellow + 'Pashmak' + $Reset
println $BgHiBlue + 'Pashmak' + $Reset
println $BgHiMagenta + 'Pashmak' + $Reset
println $BgHiCyan + 'Pashmak' + $Reset
println $BgHiWhite + 'Pashmak' + $Reset

# Other examples
println $BgHiRed + $FgBlue + $Italic + 'Pashmak' + $Reset
println $BgCyan + $BlinkSlow + 'Pashmak' + $Reset
```

Version 2
```html
import 'polor.pashm'

use polor

# Escape 
# println $escape + 'PPashmak' # warning: if remove comment other option not work !

# Base attributes or ba 
println $ba->['Reset'] + 'Pashmak' + $ba->['Reset']
println $ba->['Bold'] + 'Pashmak' + $ba->['Reset']
println $ba->['Faint'] + 'Pashmak' + $ba->['Reset']
println $ba->['Italic'] + 'Pashmak' + $ba->['Reset']
println $ba->['Underline'] + 'Pashmak' + $ba->['Reset']
println $ba->['BlinkSlow'] + 'Pashmak' + $ba->['Reset']
println $ba->['BlinkRapid'] + 'Pashmak' + $ba->['Reset']
println $ba->['ReverseVideo'] + 'Pashmak' + $ba->['Reset']
println $ba->['Cancealed'] + 'Pashmak' + $ba->['Reset']
println $ba->['CrossedOut'] + 'Pashmak' + $ba->['Reset']

# Foreground text colors or ftc
println $ftc->['FgBlack'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgRed'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgGreen'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgYellow'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgBlue'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgMagenta'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgCyan'] + 'Pashmak' + $ba->['Reset']
println $ftc->['FgWhite'] + 'Pashmak' + $ba->['Reset']

# Foreground Hi-Intensity text colors or fhitc
println $fhitc->['FgHiBlack'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiRed'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiGreen'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiYellow'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiBlue'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiMagenta'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiCyan'] + 'Pashmak' + $ba->['Reset']
println $fhitc->['FgHiWhite'] + 'Pashmak' + $ba->['Reset']

# Background text colors or btc
println $btc->['BgBlack'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgRed'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgGreen'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgYellow'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgBlue'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgMagenta'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgCyan'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgWhite'] + 'Pashmak' + $ba->['Reset']

# Background Hi-Intensity text colors
println $bhitc->['BgHiBlack'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiRed'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiGreen'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiYellow'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiBlue'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiMagenta'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiCyan'] + 'Pashmak' + $ba->['Reset']
println $bhitc->['BgHiWhite'] + 'Pashmak' + $ba->['Reset']

# Other examples
println $bhitc->['BgHiRed'] + $ftc->['FgBlue'] + $ba->['Italic'] + 'Pashmak' + $ba->['Reset']
println $btc->['BgCyan'] + $ba->['BlinkSlow'] + 'Pashmak' + $ba->['Reset']
```