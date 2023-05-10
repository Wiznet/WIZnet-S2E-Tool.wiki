**File option contents**
- [Getfile](#getfile)
- [Setfile](#setfile)

----

## Getfile

`--getfile` 옵션을 사용하여 장치의 모든 설정 정보를 확인할 수 있습니다.

**cmd_oneport.txt** 및 **cmd_twoport.txt**라는 예제 파일을 사용할 수 있습니다.

* Single device

```
# One port
$ python wizconfig.py -d 00:08:DC:XX:XX:XX --getfile cmd_oneport.txt

# Two port
$ python wizconfig.py -d 00:08:DC:XX:XX:XX --getfile cmd_twoport.txt
```

* Multiple devices

```
* One port
$ python wizconfig.py -a --getfile cmd_oneport.txt

* Two port
$ python wizconfig.py -a --getfile cmd_twoport.txt
```

장치에 대한 정보가 포함된 **getfile_0008DCXXXXXX.log**라는 로그 파일이 생성됩니다.


## Setfile

유지하고 싶은 설정을 파일로 저장하고 `--setfile` 옵션으로 설정할 수 있습니다. 매크로처럼 사용할 수 있습니다.

사용 가능한 커맨드를 확인하려면 [WIZ750SR command manual](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR/command-manual-KO)을 참조하세요.

파일에 대한 명령을 아래와 같이 작성할 수 있습니다. 다음은 예시 파일 **set_cmd.txt**입니다.

```
IM0
LI192.168.0.25
SM255.255.255.0
GW192.168.0.1
LP5000
BR12
```

커맨드를 작성한 다음, `--setfile` 옵션을 사용하여 설정합니다.

```
# Single device
$ python wizconfig.py -d 00:08:DC:XX:XX:XX --setfile set_cmd.txt

# Multiple devices
$ python wizconfig.py -a --setfile set_cmd.txt
```