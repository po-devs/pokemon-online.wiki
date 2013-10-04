## Requirements:

Qt4:
```
sudo apt-get install git g++ libzip-dev qt4-dev-tools qt4-qmake libqt4-declarative-shaders libphonon-dev qrencode-dev
```
Qt5:
Kudos to you if you figure this out.


## How to get:
```bash
user@hostname ~ $ git clone git://github.com/po-devs/pokemon-online.git
```

## Build:

```bash
qmake "CONFIG += po_server po_client"
make -k -j4
```

Note about the `CONFIG` setting: `po_all` to build *everything*, nothing to just build the client, `po_serverplugins` to build server & plugins, `po_clientplugins` to build client & plugins. The above setting builds server & client. Check [PokemonOnline.pro](https://github.com/po-devs/pokemon-online/blob/master/PokemonOnline.pro) to see all the settings.

The `-j4` setting assumes you have a quad core CPU, adjust that number to your number of cores. 
## Then to run:

```bash
cp ./scripts/start-* ./bin/
cd bin
./start-server --headless
```
or just
```bash
cp ./scripts/start-* ./bin/
cd bin
./start-server
```

or with the new version:

```bash
./Server
```