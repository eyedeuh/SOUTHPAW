![Southpaw](southpaw_main.png)

# SOUTHPAW

Jason keeps his own punches & picks up Lucia's kicks, knees & takedowns. No new animations, no menus. It uses the game's own fighting styles & switches between them before each move starts, so nothing gets cut off mid swing.

<table>
<tr>
<td align="center"><img src="kick1.gif" width="100%"></td>
<td align="center"><img src="kick2.gif" width="100%"></td>
</tr>
<tr>
<td align="center"><img src="kick3.gif" width="100%"></td>
<td align="center"><img src="kick4.gif" width="100%"></td>
</tr>
</table>

## FEATURES
  
✣ Jason's own punches up close, Lucia's kicks when your target is a step away  
✣ A chance of one of her kicks mid combo, so fights don't look the same every time  
✣ Sprint into someone for her running attacks: dropkick, running knee, spear, clothesline  
✣ Hold grab for her grapples: slams, suplexes, chokes, throws & takedowns  
✣ Never switches in the middle of a move  
✣ Works with your own binds. It reads the game's own melee, grab & sprint actions  
✣ Only changes Jason. Lucia fights the way she always does  
✣ No menus  

## WHAT'S NEW IN 0.2.1

✣ Fixed the check that keeps styles from switching mid move. It wasn't reading the game right in 0.2.0, so a swing could still get cut off now & then  
✣ Settings now load while you play. Change `kick_range` or `kick_chance`, save the file & it takes effect within a second or so  

## INSTALL
  
✣ Put **Southpaw.asi** & the **Southpaw** folder in your mods folder, next to ViceHook  
✣ Requires ViceHook  

## SETTINGS

All in `Southpaw\settings.ini`. Save the file while you play & the changes take effect right away.
  
✣ `kick_range`: how far your target has to be (in meters) before Jason kicks instead of punching. Default 1.6. Set 0 for no kicks from range  
✣ `kick_chance`: up close, the chance (0 to 100) that a strike is one of her kicks. Default 40. Set 0 for punches only up close  
✣ `strikes`, `running`, `grapple`: whose moves Jason uses for each, `jason` or `lucia`. Defaults: strikes jason, running lucia, grapple lucia  
✣ `enabled = 0` turns Southpaw off without removing it  

## KNOWN ISSUES
  
✣ Tested with keyboard & mouse. Controllers should work since it reads the game's own actions, but aren't fully tested yet  
✣ If something looks off, send your logs\southpaw.log  

Made by eyedeuh (Veil Studios). Do not re-upload or redistribute without permission.
