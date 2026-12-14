# Simulacro RA2 — Máquina de práctica y solucionario

## La máquina

- VirtualBox → **Simulacro-RA2-danylo** (importada de `SI-Limpia.ova`, MACs nuevas).
- Discos ya añadidos en el puerto SATA, en orden: `d1–d4` (1 GB), `lvm_extra` (5 GB), `imagenes` (20 GB), `restaura` (20 GB) → deberían salir como `sdb … sdh`.
- Instantáneas:
  - **Inicio simulacro** → sin discos (como pide el examen).
  - **Discos listos** → con los 7 discos. **Restaura esta para repetir el simulacro desde cero.**

Para practicar como el examen real: arranca, haz el paso 4 y 5 de la Parte 0 y cronométrate **110 min**.
No mires lo de abajo hasta terminar cada parte. Si en tu VM el grupo de volúmenes no se llama
`ubuntu-vg` / `ubuntu-lv`, usa los nombres que salgan en `sudo vgs` y `sudo lvs`.

Si falta algún programa: `sudo apt install -y mdadm cryptsetup fsarchiver`

---

## Parte 1 · RAID

```bash
lsblk                                   # SIEMPRE antes de tocar discos
# 1. RAID 5
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
cat /proc/mdstat                        # espera a que termine el resync
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /mnt/raid
sudo mount /dev/md0 /mnt/raid

# 2. Fichero de control + hash
echo "danylo" | sudo tee /mnt/raid/control.txt
sha256sum /mnt/raid/control.txt > ~/control.sha256

# 3. Fallo de sdc y reutilizarlo
sudo mdadm /dev/md0 --fail /dev/sdc
sudo mdadm /dev/md0 --remove /dev/sdc
sudo mdadm --zero-superblock /dev/sdc   # borra la info RAID anterior
sudo mdadm /dev/md0 --add /dev/sdc
watch cat /proc/mdstat                  # recovery = xx%

# 4. Comprobar
sudo mdadm --detail /dev/md0            # State: clean, Active Devices: 3, Failed: 0
sha256sum -c ~/control.sha256           # control.txt: OK
```

**5.** RAID 5 con 3×1 GB → útil **(3−1)×1 = 2 GB** (`df -h` mostrará algo menos, ~1,9 G).
RAID 10 con 4×1 GB → **2 GB útiles**, tolera **como mínimo 1 fallo** (hasta 2 si caen en espejos distintos).

---

## Parte 2 · Copias diferenciales y LUKS

Truco clave: el `sim.snar` de la completa **no se toca nunca**; cada diferencial usa una **copia** de él.
Así cada diferencial compara contra la completa, no contra la anterior (eso sería incremental).

```bash
# 1. Completa (nivel 0)
tar -czvf /backup/completa.tar.gz -g /backup/sim.snar -C /datos taller

# 2. Día 1 (los 3 echo del enunciado) y diferencial1
cp /backup/sim.snar /backup/dif.snar
tar -czvf /backup/diferencial1.tar.gz -g /backup/dif.snar -C /datos taller

# 3. Día 2 (2 echo + rm) y diferencial2
cp /backup/sim.snar /backup/dif.snar    # otra vez desde la completa
tar -czvf /backup/diferencial2.tar.gz -g /backup/dif.snar -C /datos taller

tar -tvzf /backup/diferencial1.tar.gz
tar -tvzf /backup/diferencial2.tar.gz
```

**¿Por qué diferencial2 incluye los cambios del día 1?** Porque una diferencial guarda todo lo cambiado
**desde la última copia completa** (usa la instantánea de la completa), no desde la diferencial anterior.

```bash
# 4. Recuperar solo articulo_12 (estaba en la completa)
tar -xzvf /backup/completa.tar.gz -C /restaurado taller/inventario/articulo_12.txt
ls /restaurado/taller/inventario/

# 5. Estado al final del día 2 con solo dos copias: completa + diferencial2
mkdir -p /restaurado/completo
tar -xzf /backup/completa.tar.gz     -g /dev/null -C /restaurado/completo
tar -xzf /backup/diferencial2.tar.gz -g /dev/null -C /restaurado/completo   # -g /dev/null aplica también el borrado
diff -r /datos/taller /restaurado/completo/taller && echo "IDENTICOS"

# 6. Hashes (rutas relativas, para poder verificar en el USB)
cd /backup
sha256sum completa.tar.gz diferencial1.tar.gz diferencial2.tar.gz > copias.sha256
cat copias.sha256

# 7. Medio cifrado
lsblk                                   # confirma que sde es el de 1 GB libre
sudo cryptsetup luksFormat /dev/sde     # escribe YES y la frase Simulacro-RA2-2026!
sudo cryptsetup open /dev/sde usb_cifrado
sudo mkfs.ext4 /dev/mapper/usb_cifrado
sudo mkdir -p /mnt/usb
sudo mount /dev/mapper/usb_cifrado /mnt/usb
sudo cp /backup/completa.tar.gz /backup/diferencial1.tar.gz /backup/diferencial2.tar.gz /backup/copias.sha256 /mnt/usb/
cd /mnt/usb && sha256sum -c copias.sha256   # 3 × OK

# 8. Desmontar y cerrar
cd ~
sudo umount /mnt/usb
sudo cryptsetup close usb_cifrado
lsblk                                   # ya no aparece usb_cifrado bajo sde
```

---

## Parte 3 · Imagen en caliente con instantánea LVM

```bash
sudo vgs ; sudo lvs                     # apunta nombres: aquí ubuntu-vg / ubuntu-lv

# 1. Preparar
sudo pvcreate /dev/sdf
sudo vgextend ubuntu-vg /dev/sdf
sudo vgs                                # VFree >= 4G
sudo mkfs.ext4 -L imagenes /dev/sdg
sudo mkdir -p /mnt/imagenes
sudo mount /dev/sdg /mnt/imagenes
echo "danylo $(date '+%F %T')" | sudo tee /root/control_imagen.txt

# 2. Instantánea + imagen
sudo lvcreate -L 4G -s -n snap_sim /dev/ubuntu-vg/ubuntu-lv
echo "creado despues de la instantanea" | sudo tee /root/despues.txt
sudo fsarchiver savefs -j2 /mnt/imagenes/simulacro.fsa /dev/ubuntu-vg/snap_sim
cd /mnt/imagenes
sha256sum simulacro.fsa | sudo tee simulacro.fsa.sha256
cd ~
sudo lvremove -y /dev/ubuntu-vg/snap_sim
sudo vgreduce ubuntu-vg /dev/sdf
sudo pvremove /dev/sdf
sudo vgs ; sudo pvs                     # sdf ya no está

# 3. Verificar y restaurar en vgsim/lv_sim
cd /mnt/imagenes && sha256sum -c simulacro.fsa.sha256 && cd ~
sudo fsarchiver archinfo /mnt/imagenes/simulacro.fsa
sudo pvcreate /dev/sdh
sudo vgcreate vgsim /dev/sdh
sudo lvcreate -l 100%FREE -n lv_sim vgsim
sudo fsarchiver restfs /mnt/imagenes/simulacro.fsa id=0,dest=/dev/vgsim/lv_sim
sudo mkdir -p /mnt/restaurado
sudo mount /dev/vgsim/lv_sim /mnt/restaurado

# 4. Demostrar
sudo cat /mnt/restaurado/root/control_imagen.txt      # está
sudo ls -l /mnt/restaurado/root/despues.txt           # No such file or directory
sudo diff -r /datos/taller /mnt/restaurado/datos/taller && echo "IDENTICOS"
sudo umount /mnt/restaurado
sudo vgchange -an vgsim
sudo lvs                                              # lv_sim sin la "a" de activo
```

**¿Por qué no está `despues.txt`?** La instantánea congela el volumen en el instante en que se crea
(copy-on-write). `despues.txt` se escribió en el volumen original **después**, así que no está en la
instantánea ni en la imagen hecha a partir de ella.

---

## Parte 4 · Preguntas (respuestas modelo)

**1.** Última copia: miércoles 23:00. Fallo: jueves 18:00 → se pierden **19 horas** (en la práctica, toda la
jornada del jueves). Para perder como máximo 2 h: copias **cada 2 horas o menos** en horario de trabajo
(incrementales o instantáneas frecuentes, o replicación a otro servidor), manteniendo la completa nocturna.

**2.**
- **Incrementales:** completa del domingo + incrementales de **lunes, martes y miércoles**, restauradas en orden.
  Ventaja: copias diarias pequeñas y rápidas. Inconveniente: restaurar es más lento y si se pierde una, se rompe la cadena.
- **Diferenciales:** completa del domingo + **solo la diferencial del miércoles**.
  Ventaja: restauración rápida con 2 copias. Inconveniente: cada diferencial crece día a día (más espacio y tiempo).

**3.** La instantánea LVM vive en el mismo grupo de volúmenes y depende del volumen original (copy-on-write).
La instantánea de VirtualBox es un disco diferencial que depende del `.vdi` base en el mismo host.
**La imagen de Clonezilla es la copia independiente**: es una copia completa guardada en otro medio, que sirve
aunque el disco original desaparezca. Las instantáneas no son copias de seguridad.

**4.** Ejemplos (dos riesgos + medida):
- **Confidencialidad** (el proveedor o un atacante lee los datos) → **cifrar antes de subir** (cifrado en cliente, p. ej. GPG/restic) y guardar la clave fuera de la nube.
- **Disponibilidad / dependencia** (caída de Internet o del proveedor, restauración lenta) → mantener también la **copia local** y **probar restauraciones** periódicamente; contrato con SLA.
- (Alternativa) **Ransomware o credenciales robadas** que borran la copia → **MFA** y almacenamiento **inmutable/versionado**.
- (Alternativa) **RGPD / ubicación de datos** → proveedor con centros de datos en la UE y contrato de encargado del tratamiento.
