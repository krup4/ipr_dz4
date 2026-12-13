# 6 баллов

1. Создана собственная сеть `ipr-net` в Yandex Virtual Private Cloud и подсеть `ipr_subnet` с диапазоном `10.10.0.0/24` в зоне `ru-central1-a`. На скриншотах видно и то, и другое, привязка подсети к сети и её CIDR. [Сеть](net.png), [подсеть](subnet.png)
2. Создана в Yandex Compute Cloud ВМ `ipr_vm` с Ubuntu 26.04 LTS, 2 vCPU, 2 гб RAM и диском 10 гб. На скриншотах видны статус `Running` и привязка к `ipr_subnet`. Внутренний IPv4 - `10.10.0.19`, внешний IPv4 - `89.169.128.180`. [Обзор ВМ](vm.png), [ВМ с подсетью](vm_with_subnet.png)
3. Подключился к ВМ по SSH и выполнил `hostname` и `ip -brief address`. Первая команда вывела `ipr-vm`, вторая показала локальный IP `10.10.0.19/24`. [Вывод команд по SSH](ssh_connecting.png)
