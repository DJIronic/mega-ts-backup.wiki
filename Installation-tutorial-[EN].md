
# Script require megatools package! More info, download and installation tutorial is [HERE](https://github.com/megous/megatools).
 
__7-zip installation (also required package)__
```sh
sudo apt-get update
sudo apt-get install p7zip-full
```
__download script__
```sh
git clone https://github.com/DJIronic/mega-ts-backuup.git
cd mega-ts-backuup
```
__give it permissions to run:__
```sh
chmod 777 ts_backupCZ.sh
```
__creating local backup storage (temp storing only):__
```sh
mkdir /backup
chmod 777 /backup
```
__start the script:__
```sh
./ts_backupCZ.sh
```
## Done! I strongly recommend to use this script min CRON. If you need help with it, use Google or ask me on contacts listed in script. Thanks