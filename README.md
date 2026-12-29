# Calculadora de discos para SAP B1 HANA

Página web que calcula los discos de un servidor SAP Business One sobre HANA a partir de la memoria.

## Uso

Abrir `index.html` en el navegador. No requiere instalación ni compilación.
La tipografía Montserrat se carga desde Google Fonts, así que necesita internet para verse igual.

## Reglas de cálculo (GB)

| Disco | Partición | Tipo ideal | Tamaño |
|---|---|---|---|
| DiskOS | os | Std | 32 (editable) |
| DiskData | /hana/data | Premium | 3 × memoria |
| DiskLog | /hana/log | Premium | 1 × memoria |
| DiskShared | /hana/shared | Std | 1 × memoria |
| UsrSAP | /usr/sap | Std | 64 (editable) |
| DiskBackup | /sapbackups | HDD | 512 (editable) |

- La memoria adicional aplica las mismas reglas y se suma a la base.
- Bloques de 128 GB = total / 128.
- Con 128 GB de memoria: 1248 GB en total y 9,75 bloques.

Las reglas están al inicio del script de `index.html`, en `DISKS`.
