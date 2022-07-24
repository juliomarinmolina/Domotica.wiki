## Con Linux
Info de [este enlace](https://forums.raspberrypi.com/viewtopic.php?t=180050)

identificamos el disco:

`juliomarin@portatilmarin:~$ sudo fdisk -l`

Desmontamos la unidad:

`juliomarin@portatilmarin:~$ sudo umount /dev/mmcblk0p*`

Borramos:

`sudo dd bs=8M conv=noerror,sync if=/dev/zero of=/dev/mmcblk0`

Tarda un buen rato y sin devolver nada el terminal....

## Con windows

en cmd ejecutar DiskPart 
Sale un nuevo terminal.

DISKPART> list disk

  `Núm Disco  Estado      Tamaño   Disp     Din  Gpt`

  `---------- ----------  -------  -------  ---  ---`

  `Disco 0    En línea        447 GB      0 B        *`

  `Disco 1    En línea        931 GB      0 B        *`

  `Disco 2    No hay medios      0 B      0 B`

  `Disco 3    En línea         14 GB   436 MB`

  `Disco 4    No hay medios      0 B      0 B`

  `Disco 5    No hay medios      0 B      0 B`

DISKPART> select disk 3

`El disco 3 es ahora el disco seleccionado.`

DISKPART> clean

`DiskPart ha limpiado el disco satisfactoriamente.`

DISKPART> create partition primary

`DiskPart ha creado satisfactoriamente la partición especificada.`

DISKPART>

Y en windows formatearla normalmente