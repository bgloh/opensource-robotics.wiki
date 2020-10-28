password: robotseverywhere for ubiquity**** ssid

```bash
 ssh ubuntu@10.42.0.1
```
password: ubuntu

```bash
pifi add ssid pw
```

Reboot
```bash
ssh ubuntu@192.168.0.105
```

```bash
pip install pymata
pip3 install pymata
```

인스톨 후  python 실행하여  확인 <br>

```python
from PyMata.pymata import PyMata
```

-Remove network and go back to AP mode
```bash
sudo pifi remove ssid
sudo reboot now
```
if locale error occurs
```bash
export LC_ALL=C
```

