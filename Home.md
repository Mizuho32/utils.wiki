Welcome to the utils wiki!

## LV migrate

all.sh
```bash
#!/bin/bash

lvs=()
for lv in "${lvs[@]}"
do
        echo $lv
        #echo "LinuxVG" "${lv}" "TOSHIBA" "${lv}"
        ./lvcopy.sh "LinuxVG" "${lv}" "TOSHIBA" "${lv}"
done
```

https://yoshida-eth0.hatenablog.com/entry/20120104/1325627244