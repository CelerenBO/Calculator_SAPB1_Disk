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

## Discos de Azure

| Tipo ideal | Familia de Azure |
|---|---|
| Premium | Premium SSD (P) |
| Std | Standard SSD (E) |
| HDD | Standard HDD (S) |

- **Bloques de 128 GB:** divide cada partición en discos de 128 GB; el resto usa el tamaño más chico que alcance.
- **Un disco por partición:** usa el tamaño de Azure más chico que alcance.
- Tamaños según https://learn.microsoft.com/azure/virtual-machines/disks-types

Las reglas están al inicio del script de `index.html`, en `DISKS`, y los tamaños de Azure en `TIERS`.
