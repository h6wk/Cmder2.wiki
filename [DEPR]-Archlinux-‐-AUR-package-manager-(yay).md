Install yay package manager to get the MS TTFs

https://aur.archlinux.org/packages/yay

https://www.youtube.com/watch?v=NzNuFN9hqjI

==== Installing yay ====

1. git clone https://aur.archlinux.org/yay.git
2. cd yay
3. makepkg -si

===== How to use yay ====

yay (nothing else) -- Updates repos and system + AUR packages

yay (search terms) -- Searches for packages in the repos and AUR
(Using the same formatting as pacman -Ss)

yay -S (or) -U (or) -R -- Same as their pacman equivalents, but with AUR support
(So for example, yay -S davinci-resolve installs Davinci Resolve from the AUR)

=== Some useful commands: ===

* yay -Syu -- Updates the entire system like pacman, but also updates AUR
* yay -c -- Cleans unused packages
* yay -Sc -- Cleans pacman & AUR package caches
* yay --noconfirm (options) -- Skips all y/n and other checks
* yay -G (AUR package) -- Downloads PKGBUILDs for an AUR package
* yay -P --stats -- list useful statistics regarding system packages



***
Download and install ms ttf:

https://www.youtube.com/watch?v=suO_eUrc7dk


***
Outcome: Not working within container environment without systemd!!!
