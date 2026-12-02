<div align="center">

# 🔵 chili-clonedisk

**Chili Utility for clone disk**

Clonagem de discos e partições, criação e restauração de imagens e cópia pela rede via SSH, com interface `dialog` no terminal.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

![Menu principal](assets/01-menu-principal.png)

</div>

---

## Recursos

### Operações

| Menu | Operação |
|------|----------|
| **Clonar (local)** | Disco -> Disco · Partição -> Partição |
| **Criar imagem** | Disco -> Imagem · Partição -> Imagem |
| **Restaurar imagem** | Imagem -> Disco · Imagem -> Partição · ISO -> Pendrive/Disco |
| **Rede (SSH)** | 9 operações entre máquina local e remota (veja abaixo) |
| **Listar Discos** | Discos detectados, com `fdisk -l` e `smartctl --all` em **Info disco** |
| **Seletor de temas** | Tema da interface `dialog` |
| **Idioma da interface** | Troca o idioma a partir das traduções instaladas |

### Formatos de imagem

| Formato | Extensão | Ferramenta |
|---------|----------|------------|
| raw | `.img` | `pv` |
| qcow2 | `.qcow2` | `qemu-img` |
| zstd | `.img.zst` | `zstd --adapt` |
| xz | `.img.xz` | `xz` |
| gzip | `.img.gz` | `gzip` |

Todos os formatos podem ser restaurados: imagens `qcow2` são convertidas com `qemu-img` e as comprimidas são descomprimidas durante a gravação.

### Integridade

- toda imagem criada (local ou remota) ganha um `<imagem>.sha256` (formato do `sha256sum -c`) e uma ficha `<imagem>.info` com origem, host, modelo, serial, tamanhos, formato, data, hashes e tabela de partições da origem
- antes de restaurar, confere o sha256 (ou o checksum embutido do zstd/xz/gzip, ou a estrutura do qcow2); imagem corrompida ou alterada é bloqueada
- depois de gravar, pode reler o destino e comparar com o hash do que foi enviado

### Segurança de dados

- o disco do sistema nunca aparece como destino
- destino em uso (montagem, swap, LVM/LUKS/RAID, processo com o dispositivo aberto, pool ZFS) é bloqueado; origem em uso gera aviso
- impede origem e destino iguais, inclusive quando o "remoto" é a própria máquina
- avisa quando o destino é menor que a origem ou a imagem é maior que o destino
- bloqueia gravar a imagem dentro do próprio disco de origem, em diretório sem escrita, imagem > 4 GiB em FAT32 e falta de espaço
- backup da tabela de partições do destino (`sfdisk -d`) antes de gravar
- novos UUIDs opcionais depois de clonar (disk-id, PARTUUID, ext2/3/4, xfs, btrfs, vfat, ntfs, swap e LVM)

### Log

Cada execução gera um log em `/tmp/chili-clonedisk-AAAAMMDD-HHMM.log` com operação, origem, destino, resultado e tempo.

---

## Telas

### Escolha do disco

A lista mostra dispositivo, barramento, tamanho, tabela de partições, rótulo e modelo.

![Seleção do disco de origem](assets/03-selecao-disco.png)

### Criar imagem

Escolha do formato:

![Formato da imagem](assets/04-formato-imagem.png)

Dados do disco e nome do arquivo (o nome sugerido pode ser editado):

![Nome da imagem](assets/05-nome-imagem.png)

Confirmação antes de começar:

![Confirmação](assets/06-confirmacao.png)

Progresso da cópia e, em seguida, o cálculo do sha256:

![Clonagem em andamento](assets/07-progresso.png)

![Verificação de integridade](assets/08-integridade.png)

Resumo final:

![Clonagem concluída](assets/09-resultado.png)

### Restaurar imagem

São procuradas imagens no diretório atual e, se não houver nenhuma, em `~/.chili-fr/vdisk`.

![Seleção da imagem](assets/10-restaurar-imagem.png)

O botão **Info imagem** mostra a ficha gravada junto da imagem:

![Info imagem](assets/11-info-imagem.png)

### Rede (SSH)

![Menu Rede](assets/02-menu-rede.png)

- login por **chave pública**; se não houver, pede a senha (via `sshpass`) e depois oferece configurar o acesso por chave
- remotos usados ficam salvos em `~/.config/chili-clonedisk/remotos.conf` (sem senha, permissão 600)
- a sessão continua conectada ao mesmo remoto entre uma cópia e outra
- as ferramentas do computador remoto são conferidas logo após o login; se faltar alguma, mostra o pacote e o comando de instalação para a distro remota
- ao trazer uma imagem do remoto com zstd/xz/gzip, a compressão é feita no remoto e só o fluxo comprimido passa pela rede

![Clonagem para imagem remota](assets/12-rede-ssh.png)

---

## Dependências

Obrigatórias (o programa oferece instalar as que faltarem no Void/VoidBR, ChiliLinux, Arch, Manjaro e BigLinux):

| Comando | Pacote |
|---------|--------|
| `dd`, `numfmt`, `stdbuf` | coreutils |
| `awk` | gawk |
| `ionice`, `fdisk`, `sfdisk`, `blockdev`, `lsblk`, `findmnt` | util-linux |
| `dialog` | dialog |
| `pv` | pv |
| `tput` | ncurses |
| `find` | findutils |
| `smartctl` | smartmontools |
| `gettext` | gettext |
| `ssh-keygen` | openssh |

Opcionais:

| Comando | Usado em |
|---------|----------|
| `zstd`, `xz`, `gzip` | imagens comprimidas |
| `qemu-img` | imagens qcow2 |
| `ssh`, `sshpass` | operações de rede (`sshpass` só para login por senha) |
| `chili-iso2usb` | ISO -> Pendrive/Disco |
| `chili-dialog-theme-selector` | seletor de temas |

---

## Uso

```bash
sudo chili-clonedisk
```

| Opção | Descrição |
|-------|-----------|
| `-h`, `--help` | mostra a ajuda e sai |
| `-V`, `--version` | mostra a versão e sai |

Sem `sudo`, o programa pede elevação de privilégios sozinho. O terminal precisa ter pelo menos **80 × 24** caracteres.

---

## ⚠️ Aviso

Gravar em um disco ou partição **apaga todo o conteúdo do destino**. Confira o dispositivo de destino antes de confirmar.

---

## Autor

Copyright (c) 2019-2026 **Vilmar Catafesta** <vcatafesta@gmail.com>
Copyright (c) 2019-2026 **ChiliLinux Development Team** — <https://chililinux.com>
