# devenvironment
Ambiente Linux atual e minimal baseado no Arch Linux, utilizando kernel LTS e armazenamento criptografado com LUKS e LVM.

----
#### Particionamento ideal
/dev/sda1	600 MB	Boot <br>
/dev/sda2	Restante do disco	LVM on LUKS

#### Pacotes iniciais
sudo pacman -S ufw xorg i3-wm i3status pavucontrol kitty ly fastfetch htop nano vim git firefox 
