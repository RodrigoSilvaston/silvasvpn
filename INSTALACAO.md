# 📖 Manual de Instalação — Silvas VPN

Guia completo passo a passo para instalar, migrar e atualizar o **Silvas VPN** em **Windows**, **Linux Desktop**, **Linux Servidor (Headless/Proxmox)** e **Android**.

---

## 📑 Índice
1. [Windows (10, 11, Home, Pro, Enterprise, LTSC, LTSB e Server 2016+)](#-1-windows)
2. [Linux Desktop (Ubuntu, Debian, Arch, Fedora, Mint, openSUSE)](#-2-linux-desktop)
3. [Linux Servidor / Headless (Debian, Proxmox VE, Ubuntu Server, LXC)](#-3-linux-servidor--headless)
4. [Android (8.0 ou superior)](#-4-android)
5. [Atualizações Automáticas](#-5-atualizações-automáticas)
6. [Solução de Problemas Comuns](#-6-solução-de-problemas)

---

## 🪟 1. Windows

O instalador único **`SilvasVPN-2.1.0-Setup.exe`** funciona em **todas as edições do Windows x64**:
- Windows 10 e Windows 11 (Home, Pro, Enterprise, Education, LTSB, LTSC)
- Windows Server 2016, 2019, 2022 e 2025 (físico ou VM no Proxmox, Hyper-V, VMware, RDP)

### Instalação Passo a Passo
1. Baixe **`SilvasVPN-2.1.0-Setup.exe`** na página de [Releases](https://github.com/RodrigoSilvaston/silvasvpn/releases/latest).
2. Clique com o botão direito e escolha **Executar como administrador**.
3. Selecione as opções desejadas:
   - **Instalar adaptador virtual Gigabit TAP (`Silvas VPN Ethernet`)**: instala o driver assinado WHQL TAP-Windows6.
   - **Importar IP `26.x.x.x`, hostname e salas do Radmin VPN original** *(aparece se o Radmin original estiver instalado)*: mantém exatamente o mesmo IP e todas as suas salas.
   - **Desinstalar e remover Radmin VPN original mantendo a rede**: remove os arquivos/serviços antigos deixando apenas o Silvas VPN.
   - **Conectar no boot antes do login (`SYSTEM`) + bandeja**: o computador já sobe conectado na VPN mesmo antes de alguém fazer login no Windows.
4. Clique em **Instalar Silvas VPN** (ou **Atualizar Silvas VPN**) e aguarde a conclusão.

### Instalação Silenciosa (Script / Server Core)
```cmd
SilvasVPN-2.1.0-Setup.exe --silent
```

### Desinstalação
- Pelo **Painel de Controle / Configurações → Aplicativos → Silvas VPN**, ou executando o instalador com `--uninstall`.

---

## 🐧 2. Linux Desktop

Compatível com **X11** e **Wayland** e qualquer placa de vídeo (**Intel, AMD, NVIDIA e driver genérico**).

### Instalação / Atualização Passo a Passo
1. Baixe **`silvas-vpn-2.1.0-linux-x86_64.tar.xz`**.
2. Abra o terminal na pasta onde o arquivo foi baixado e execute:
   ```bash
   tar -xJf silvas-vpn-2.1.0-linux-x86_64.tar.xz
   cd silvas-vpn-2.1.0-linux-x86_64
   sudo bash install.sh
   ```
3. O script detecta automaticamente sua distribuição (`apt`, `pacman`, `dnf`, `zypper`), instala as dependências necessárias, ativa o módulo `/dev/net/tun`, configura o Polkit/Sudoers e cria o atalho **Silvas VPN** no menu do sistema.

> 💡 **Atualizando uma instalação existente sem perguntas:**
> ```bash
> sudo bash install.sh --update -y
> ```
> Seu IP `26.x.x.x`, nome da máquina e salas são preservados integralmente.

---

## 🖥️ 3. Linux Servidor / Headless

Ideal para servidores sem interface gráfica (**Debian, Proxmox VE, Ubuntu Server, containers LXC, VPS**). Possui **zero dependências gráficas** (sem X11, Wayland, GTK ou OpenGL).

### Instalação Passo a Passo
1. Baixe **`silvas-vpn-server-2.1.0-linux-x86_64.tar.xz`** no servidor:
   ```bash
   tar -xJf silvas-vpn-server-2.1.0-linux-x86_64.tar.xz
   cd silvas-vpn-server-2.1.0-linux-x86_64
   sudo bash install-server.sh
   ```
2. Ative a VPN e faça login na sua sala:
   ```bash
   sudo silvasvpn start
   silvasvpn join NomeDaSuaSala SenhaDaSala
   silvasvpn status
   ```
3. Para iniciar automaticamente junto com o servidor (antes de qualquer login):
   ```bash
   sudo silvasvpn autostart on
   ```

### Observação para Containers LXC no Proxmox VE
Se estiver rodando dentro de um **container LXC sem privilégios** no Proxmox, libere o dispositivo `/dev/net/tun` no host Proxmox editando `/etc/pve/lxc/<ID>.conf`:
```ini
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```
Depois reinicie o container (`pct reboot <ID>`).

---

## 📱 4. Android

Compatível com **Android 8.0 (Oreo)** ou superior. Não requer root.

### Instalação Passo a Passo
1. Baixe **`silvas-vpn-android-2.1.0.apk`** no seu celular.
2. Toque no arquivo para instalar (se o Android solicitar, habilite **"Permitir desta fonte"** para o navegador ou gerenciador de arquivos).
3. Abra o **Silvas VPN**, toque no botão **Ligar** e aceite a permissão padrão de VPN do Android.
4. Use **Entrar em Rede** ou **+ Criar Rede** para conectar-se às mesmas salas dos seus computadores Windows e Linux.

---

## 🔄 5. Atualizações Automáticas

O Silvas VPN verifica novas versões diretamente nas Releases deste repositório (`RodrigoSilvaston/silvasvpn`):

- **Windows & Linux Desktop:** Abra **Configurações (⚙️)** → **Atualizações** → **Procurar atualizações**.
- **Linux Servidor / CLI:** Execute `silvasvpn update` (ou `silvasvpn update --check` apenas para consultar).
- **Android:** Abra **Configurações** → card **Sobre** → **Procurar atualizações**.

---

## 🛠️ 6. Solução de Problemas

- **Linux (`silvasvpn0` não sobe):** Verifique se `/dev/net/tun` existe (`ls -l /dev/net/tun`). Em VMs/LXC sem módulo carregado, execute `sudo modprobe tun`.
- **Windows ("Permissão TAP pendente"):** Execute o Silvas VPN como **Administrador** ou reinstale executando o `SilvasVPN-2.1.0-Setup.exe` como Administrador.
- **Acessar pastas compartilhadas (SMB) no Linux:** Clique com o botão direito sobre o dispositivo na lista e escolha **Abrir pastas compartilhadas**, ou acesse `smb://26.x.x.x` no gerenciador de arquivos (Dolphin/Nautilus/Thunar).
