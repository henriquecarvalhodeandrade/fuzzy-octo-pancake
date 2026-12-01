# 01. Processo de Boot (BIOS/UEFI, Bootloader e Kernel)

## Etapas da Inicialização do Linux
Quando o computador é ligado, o carregamento do sistema ocorre em fases sequenciais:

```text
[1. Firmware: BIOS / UEFI]
        ↓
[2. Bootloader: GRUB2]
        ↓
[3. Kernel Linux + initramfs]
        ↓
[4. Processo PID 1: systemd]
        ↓
[5. Serviços, Rede e Login (TTY / Display Manager)]
```

### 1. Firmware (BIOS ou UEFI)
* Executa o **POST** (*Power-On Self-Test*) para verificar integridade básica de CPU, memória e periféricos.
* **BIOS (Legacy):** Lê os primeiros 512 bytes do disco (**MBR** — *Master Boot Record*) para localizar o carregador de inicialização.
* **UEFI (Moderno):** Lê arquivos `.efi` armazenados na partição **ESP** (*EFI System Partition*, formatada em FAT32) em discos com tabela **GPT**.

### 2. Bootloader (GRUB2)
* O **GRUB2** (*Grand Unified Bootloader*) exibe o menu de escolha de sistema operacional ou versão do kernel.
* Carrega a imagem compactada do kernel (`vmlinuz`) e o sistema de arquivos inicial em RAM (`initrd` / `initramfs`) para a memória.

### 3. Inicialização do Kernel e `initramfs`
* O kernel descompacta a si mesmo, inicializa os controladores de hardware e monta o `initramfs` (que contém os drivers necessários para acessar o disco raiz real, LVM ou partições criptografadas LUKS).
* Em seguida, monta o sistema de arquivos raiz (`/`) e inicia o primeiro processo do espaço de usuário (**PID 1**).
