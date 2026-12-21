<div align="center">
  <img src="assets/silvas-vpn.png" alt="Silvas VPN Logo" width="128" height="128" />
  <h1>Silvas VPN</h1>
  <p><strong>VPN Mesh P2P nativa, leve e multiplataforma em Rust — compatível com salas Radmin VPN (26.0.0.0/8)</strong></p>

  <p>
    <a href="https://github.com/RodrigoSilvaston/silvasvpn/releases/latest">
      <img src="https://img.shields.io/github/v/release/RodrigoSilvaston/silvasvpn?label=Vers%C3%A3o&color=e62438&style=for-the-badge" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20%7C%20LTSC%20%7C%20Server-0078D6?style=for-the-badge&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/Linux-Desktop%20%26%20Headless-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
    <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android" />
  </p>

  <p>
    <a href="#-downloads">Downloads</a> •
    <a href="INSTALACAO.md">Manual de Instalação</a> •
    <a href="#-recursos-principais">Recursos</a> •
    <a href="#-comandos-cli-linux-headless">CLI Servidor</a>
  </p>
</div>

---

## 📌 Sobre o Projeto

O **Silvas VPN** é um cliente VPN Mesh P2P completo escrito em **Rust** (com app nativo para **Android**), projetado para conectar computadores **Windows**, **Linux Desktop**, **servidores Linux sem interface gráfica (Headless)** e **smartphones Android** nas mesmas redes virtuais `26.0.0.0/8`, com acesso direto a pastas compartilhadas (SMB), área de trabalho remota (RDP), jogos em LAN, SSH e serviços internos.

> 📖 **Quer o passo a passo completo com imagens e dicas?** Acesse o **[Manual de Instalação Completo (`INSTALACAO.md`)](INSTALACAO.md)**.

---

## ✨ Recursos Principais

- **🔗 Compatibilidade Total entre Plataformas:** Windows, Linux Desktop, Linux Servidor (Debian/Proxmox/Ubuntu) e Android conversam na mesma sala privada e rede `26.x.x.x`.
- **⚡ Baixa Latência & P2P Direto:** Hole punching UDP agressivo, buffers de socket de 512 KB, `TCP_NODELAY`, MTU otimizado (`1380`) sem fragmentação e fallback automático para TCP/Relay quando necessário.
- **🎨 Interface Moderna & 12 Temas:** Modos **Escuro** e **Claro** nas paletas Vermelho, Azul, Verde, Amarelo, Preto & Branco e Cinza.
- **🖥️ Universal em Qualquer Windows:** Funciona no Windows 10, Windows 11 (Home, Pro, Enterprise, LTSC, LTSB) e **Windows Server 2016/2019/2022/2025** (inclusive em VMs Proxmox/Hyper-V/RDP sem GPU 3D, graças ao renderizador GDI automático).
- **🔄 Migração Automática:** O instalador Windows detecta o Radmin VPN oficial, preserva o **IP `26.x.x.x`**, hostname e salas, remove o antigo e ativa o serviço pré-login (`SYSTEM`).
- **☁️ Auto-Atualização Integrada:** Verificação e atualização pelo próprio aplicativo (Windows, Linux e Android) ou via `silvasvpn update` no terminal.

---

## 📥 Downloads

Baixe a versão mais recente na aba **[Releases](https://github.com/RodrigoSilvaston/silvasvpn/releases/latest)**:

| Plataforma | Arquivo | Descrição |
| :--- | :--- | :--- |
| **Windows (x64)** | `SilvasVPN-2.1.0-Setup.exe` | Instalador/atualizador único para Windows 10/11, LTSC/LTSB e Server 2016+ |
| **Linux Desktop (x64)** | `silvas-vpn-2.1.0-linux-x86_64.tar.xz` | Versão gráfica + CLI + bandeja do sistema (X11 e Wayland) |
| **Linux Headless / Servidor** | `silvas-vpn-server-2.1.0-linux-x86_64.tar.xz` | Versão 100% texto (`silvasvpn`), zero dependências gráficas (Debian/Proxmox) |
| **Android (8.0+)** | `silvas-vpn-android-2.1.0.apk` | App nativo com `VpnService` (não requer root) |

> 🔐 Todos os arquivos acompanham um arquivo `.sha256` correspondente para verificação de integridade.

---

## 🚀 Início Rápido

### Windows
1. Baixe `SilvasVPN-2.1.0-Setup.exe` e execute como **Administrador**.
2. Clique em **Instalar Silvas VPN** (ou **Atualizar Silvas VPN**).
3. Se você já usava o Radmin VPN oficial, marque a opção para **migrar seu IP e salas** automaticamente.

### Linux Desktop
```bash
tar -xJf silvas-vpn-2.1.0-linux-x86_64.tar.xz
cd silvas-vpn-2.1.0-linux-x86_64
sudo bash install.sh
```

### Linux Servidor (Headless / Proxmox / Debian)
```bash
tar -xJf silvas-vpn-server-2.1.0-linux-x86_64.tar.xz
cd silvas-vpn-server-2.1.0-linux-x86_64
sudo bash install-server.sh
```

---

## 💻 Comandos CLI (`silvasvpn` — Linux Headless)

| Comando | Ação |
| :--- | :--- |
| `silvasvpn -h` | Lista completa de comandos e ajuda |
| `silvasvpn start` | Liga a VPN em segundo plano |
| `silvasvpn stop` | Desliga a VPN e remove a interface `silvasvpn0` |
| `silvasvpn status` | Exibe IP `26.x.x.x`, hostname, salas e peers |
| `silvasvpn watch` | Painel em tempo real no terminal |
| `silvasvpn join <sala> [senha]` | Entra em uma sala existente |
| `silvasvpn create <sala> [senha]` | Cria uma nova sala privada |
| `silvasvpn ping --all` | Mede a latência (ms) para todos os peers |
| `silvasvpn rename <novo-nome>` | Altera o nome da máquina ao vivo nas salas |
| `silvasvpn autostart on` | Ativa inicialização automática no boot (`systemd`) |
| `silvasvpn update` | Verifica e aplica atualizações via GitHub Releases |

---

## 📄 Licença

Consulte os arquivos [LICENSE](LICENSE) e [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) para mais detalhes.
