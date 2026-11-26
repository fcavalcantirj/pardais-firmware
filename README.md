# Pardais firmware

Signed firmware releases for the **Pio**, the optional dash device of [Pardais](https://pardais.app): a speed-camera alarm built on an **M5Stack StickS3** that pairs with the Pardais app on iPhone and Android over Bluetooth. Binaries only.

**Português** · [English](#english)

## O que ele faz

O Pio fica no painel do carro e apita antes de cada radar e quando você passa do limite. Funciona com o app Pardais pelo Bluetooth, sem conta.

- **Instalar pelo navegador:** [pardais.app/pio/firmware](https://pardais.app/pio/firmware), num computador com Chrome ou Edge e um cabo USB-C de dados. Num StickS3 novo ou com outro firmware, segure o botão lateral **pequeno** até a luz verde piscar (modo de gravação) e escolha **Instalação limpa**.
- **Como usar:** [pardais.app/como-usar](https://pardais.app/como-usar)

## English

The Pio sits on the car's dash and beeps before each speed camera and when you go over the limit. It works with the Pardais app over Bluetooth, no account.

- **Install from your browser:** [pardais.app/pio/firmware](https://pardais.app/pio/firmware) on a computer with Chrome or Edge and a USB-C data cable. On a StickS3 straight from the box or running other firmware, hold the **small** side button until the green light flashes (download mode), then choose **Instalação limpa** (clean install).
- **Hardware:** M5Stack StickS3.

## Releases

Each release carries a `manifest.json` signed with ECDSA P-256 (`manifest.sig`). The install page checks the signature and every file's SHA-256 before writing. Each release has the four flash parts (bootloader, partition table, boot_app0, firmware) at their offsets; never a merged image, so an update keeps the stored settings and databases.
