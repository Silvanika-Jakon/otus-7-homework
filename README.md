# Домашнее задание: Работа с загрузчиком
## Задание  
1) Включить отображение меню Grub.
2) Попасть в систему без пароля несколькими способами.
3) Установить систему с LVM, после чего переименовать VG.

  
## Выполнение:  
# Задание 1. 
Закоментировала запись GRUB_TIMEOUT_STYLE=hidden и поставила таймаут в 10 секунд.
```
root@efilimonova-infra:~# nano /etc/default/grub
root@efilimonova-infra:~# update-grub
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/99-ansible.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-55-generic
Found initrd image: /boot/initrd.img-6.8.0-55-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
Adding boot menu entry for UEFI Firmware Settings ...
done
```
![alt text](image.png)

# Задание 2.
Был затык почему-то с Ubuntu 24.04, нужно было указывать не /bin/bash, а /bin/sh
![alt text](image-1.png)

![](image-2.png)
# Задание 3.
```
root@efilimonova-infra:~# vgs
  VG  #PV #LV #SN Attr   VSize  VFree
  vg0   1   1   0 wz--n- <9.00g    0

vgrename vg0 ubuntu-otus

```
Стало интересно, почему нельзя обновить конфиг через update-grub - вот почему.   

```
root@efilimonova-infra:~# update-grub
/usr/sbin/grub-probe: error: failed to get canonical path of `/dev/mapper/vg0-root'.
```

![alt text](image-3.png)
