# Instalace:
## Ke běhu je potřeba nástroj megatools! Více o nástroji a návod na jeho instalaci najdete [ZDE](https://github.com/megous/megatools).

__Instalace balíčku 7-zip:__
```sh
sudo apt-get update
sudo apt-get install p7zip-full
```
__Stažení scriptu__
```sh
git clone https://github.com/DJIronic/mega-ts-backuup.git
cd mega-ts-backuup
```
__Udělení práv k běhu:__
```sh
chmod 777 ts_backupCZ.sh
```
__Vytvoření složky pro ukládání záloh:__
```sh
mkdir /backup
chmod 777 /backup
```
__spuštění scriptu:__
```sh
./ts_backupCZ.sh
```
## Hotovo! Script doporučuji nastavit do CRONa. Pokud si s tím nevíte rady, kontaktujte mě na místech uvedených ve scriptu.