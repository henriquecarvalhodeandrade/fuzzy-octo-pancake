# 03. Particionamento, Sistemas de Arquivos e Instalação

## Esquemas de Particionamento (MBR vs. GPT)
* **MBR (Master Boot Record):** Suporta discos de até **2 TB** e no máximo **4 partições primárias** (ou 3 primárias + 1 estendida com partições lógicas).
* **GPT (GUID Partition Table):** Padrão moderno exigido pelo UEFI. Suporta discos acima de 2 TB e até **128 partições** nativas sem necessidade de partições estendidas.

## Esquema Recomendado de Partições no Linux
* **`/boot/efi` (512 MB, FAT32):** Obrigatória em sistemas UEFI.
* **`/` (Raiz, ext4 ou Btrfs):** Armazena o sistema operacional e aplicativos.
* **`swap` (Área de troca):** Espaço em disco (partição ou *swapfile*) usado como extensão da memória RAM e para hibernação.
* **`/home` (ext4 ou XFS):** Isola os arquivos pessoais e configurações dos usuários, facilitando reinstalações ou troca de distribuição sem perda de dados.

## Principais Sistemas de Arquivos (Filesystems)
* **ext4:** Padrão na maioria das distribuições Linux (Debian, Ubuntu). Estável, maduro e com *journaling* (proteção contra corrupção em quedas de energia).
* **XFS:** Alto desempenho para arquivos grandes e sistemas corporativos (padrão no RHEL).
* **Btrfs:** Sistema moderno *Copy-on-Write* (CoW) com suporte nativo a *snapshots*, compressão transparente e subvolumes (padrão no Fedora e openSUSE).
* **VFAT / FAT32 e exFAT:** Compatibilidade universal entre Linux, Windows e macOS (usado em pendrives e na partição EFI).

## Verificando Discos e Montagens no Terminal
```bash
lsblk               # Lista dispositivos de bloco (discos e partições) em árvore
df -h               # Mostra o espaço livre e usado das partições montadas
cat /etc/fstab      # Arquivo que define as montagens automáticas durante o boot
```
