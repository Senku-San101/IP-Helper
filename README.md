<div align="center">

<img src="./banner.svg" alt="IP Command Helper" width="100%" />

<p>
  <img src="https://img.shields.io/badge/Bash-Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-iproute2-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/License-MIT-00E5A3?style=for-the-badge" />
</p>

</div>

### 📖 Overview

**IP Command Helper** is an interactive, menu-driven Bash tool for managing Linux network interfaces, addresses, routes, and neighbor tables using the built-in kernel `ip` command (`iproute2`).

---

### ✨ Features

- 🔗 **Link Module (Layer 2)** — Bring interfaces UP/DOWN, set MTU, change MAC addresses, toggle promiscuous mode, and create VLANs, bridges, and bonds.
- 🌐 **Address Module (Layer 3)** — Add, delete, flush, and inspect IP addresses with CIDR notation.
- 🛣️ **Route Module** — View, add, delete, and flush static routes in the routing table.
- 👥 **Neighbor Module (ARP/NDP)** — Manage, add, delete, and flush ARP/neighbor cache entries.
- 🛡️ **Safe & Persistent** — Previews every command before execution, logs actions to `/tmp/ip-command-helper.log`, and supports persisting configs to `/etc/network/interfaces.d/`.

---

### 📦 Installation

Requires a Linux system with `iproute2` and `bash`.

```bash
git clone https://github.com/Senku-San101/IP-Helper.git
cd IP-Helper
chmod +x IP-Helper.sh
```

---

### 🚀 Usage

```bash
# Run interactively (prompts for sudo when needed)
./IP-Helper.sh

# Or run directly with sudo
sudo ./IP-Helper.sh
```

---

### 📄 License

Licensed under the [MIT License](./LICENSE).
