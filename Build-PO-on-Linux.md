Requirements:

```
libzip-dev qt4-dev-tools qt4-qmake libqt4-declarative-shaders libphonon-dev qrencode-dev
```


```
qmake "CONFIG += po_server po_client"
```

```
make -k -j4
```

Then to run:

```
cp ./scripts/start-* ./bin/
```
```
cd bin
```
```
./start-server --headless
```
or just
```
./start-server
```