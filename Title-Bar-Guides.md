# Top / Bottom Bars for Wingo!

For those of you coming from a Tiling window manager that has a built in bar, as many do to find yourself without a top bar could seem a little daunting. Fortunately for you, with Wingo comes choice. There are many options I will most likly leave out, as this is Linux and new options are always appearing, but I hope this article will help new comers get to a point they like.

## Tint2

Wingo in float mode reminded me a lot of openbox. This is why my first suggestion would be tint2. For those of you who have used openbox, a common bar that extends openbox is the tint2. 

Tint2, supports transparency, supports multiple workspaces, shows nice looking icons, and has a clock. It also works right out of the box with wingo! Arch Linux users have tint2 in the official repositories and can install it using:

`sudo pacman -S tint2`

Launching tint2 at startup is a breeze, simply go into your ~/.xinitrc and add this line before exec wingo:
` tint2 -c $HOME/.config/tint2.conf &`

Note the -c flag shows where you would like the tint2 configuration file to be loaded from. I will offer my tint2.conf file as a starter for people. However there are many examples listed here:
`http://crunchbang.org/forums/viewtopic.php?id=3232`
and the official tint2 configuration wikki is:
`https://code.google.com/p/tint2/wiki/Configure`
And the Archlinux resource:
`https://wiki.archlinux.org/index.php/Tint2`

***

## Dzen2

Another fantastic option is Dzen2 often piped in with conky-cli information. Note conky-cli has a lower memory footprint then the full conky, its recommended you install this one from the AUR unless you have memory to spare.

Dzen2 can be installed from the Official Archlinux repository at:
` sudo pacman -S Dzen2 `

In order to work properly dzen2 has to be started with the _-dock_ flag. 

An example of starting this in the .xinitrc would be:
` conky | dzen2 -dock `

Dzen2 is a great choice because not only can it show a bunch of information, but supports:
* Colors
* Xbm Icons
* Left - Center - Right Alignment
* Slave Menu's on mouse events

On top of that Conky allows you to display system information, as well as python scripts. An example of a python script would be from pywingo 
`https://github.com/BurntSushi/pywingo/blob/master/examples/dzen-workspaces.py`
Which shows your current workspaces (kinda like dwm) on the dzen bar. To use this, in your conky configuration file: (conkyrc)
* ${exec ~/.scripts/wingo-workspace-dzen2.py}
* ${execpi 300 python ~/.scripts/wingo-workspace-dzen2.py}

An example of displaying an Icon in your dzen:
* ^i(/home/jacob/icons/note1.xbm)

And a simple example of changing your colors in dzen:
^fg(\#c1827c)

And the top part of conky that I use, for an example:
`out_to_console yes
out_to_x no
background no
update_interval 2
total_run_times 0
use_spacer none
mpd_host          	localhost
mpd_port		6600`

More information about dzen2 can be found: https://github.com/robm/dzen

## Amanda Go Bar!
Launcher / Clock display bar written in Go for Wingo.

More information coming soon as I test the bar!
