<p align="center">
  <!-- Анімований банер: assets/banner.svg -->
  <img src="assets/banner.svg" width="100%" alt="Grafana-style infrastructure dashboard: targets, alerts, vSphere, Active Directory, Deye power, CPU, uplink traffic, datastores, alert list" />
</p>


### 🧑‍💻 About me

- 🖥️ **VMware ESXi 8.0 / vSphere** cluster: 4 hosts, 35–45 VMs. Migrated every VM from Proxmox to ESXi.
- 👥 **Active Directory** built from scratch: several domain controllers with replication, DNS, DHCP, GPO, ~80 users.
- 📈 **Monitoring for 40+ targets** with Prometheus, Grafana, Alertmanager and Zabbix: network gear, DCs, NAS, ~17 Linux servers, Kubernetes, vSphere. Alerts go to Discord, and the stack deploys through its own CI pipeline.
- ⚙️ **Terraform + Ansible roles run by self-hosted GitLab CI/CD** that deploy VMs and services, including into Kubernetes.
- 🪵 **Centralised logging and backups**: Loki + Promtail, Grafana Alloy, ELK; Proxmox Backup Server, Veeam; PostgreSQL/MySQL replication.
- 🌐 **Networks** on Cisco, MikroTik and Alcatel-Lucent; topology rebuilt and configured in PNETLab.

<p align="center">
  <!-- Анімований термінал: assets/terminal.svg -->
  <a href="https://github.com/dedvbnSS/homelab_iac"><img src="assets/terminal.svg" width="100%" alt="Terminal: terraform plan and apply create a VM on vSphere, ansible-playbook configures it, Prometheus now sees 42 targets up" /></a>
</p>

---

### 🚀 MY TECHSTACK

<table>
  <tr>
    <td><b>💻 OS</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/linux.svg" width="46" height="46" alt="Linux" title="Linux" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/ubuntu.svg" width="46" height="46" alt="Ubuntu" title="Ubuntu" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/debian.svg" width="46" height="46" alt="Debian" title="Debian" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/windows-10.svg" width="46" height="46" alt="Windows Server" title="Windows Server" style="border-radius: 10px; margin-right: 2px;" />
    </td>
  </tr>
  <tr>
    <td><b>🖥️ Virtualization & storage</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/vmware-esxi.svg" width="46" height="46" alt="VMware ESXi / vSphere" title="VMware ESXi / vSphere" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/proxmox-light.svg" /><img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/proxmox.svg" width="46" height="46" alt="Proxmox" title="Proxmox" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/proxmox-backup-server.svg" width="46" height="46" alt="Proxmox Backup Server" title="Proxmox Backup Server" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/veeam.svg" width="46" height="46" alt="Veeam" title="Veeam" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/truenas.svg" width="46" height="46" alt="TrueNAS" title="TrueNAS" style="border-radius: 10px; margin-right: 2px;" />
    </td>
  </tr>
  <tr>
    <td><b>⚙️ IaC & CI/CD</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/terraform.svg" width="46" height="46" alt="Terraform" title="Terraform" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/ansible-light.svg" /><img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/ansible.svg" width="46" height="46" alt="Ansible" title="Ansible" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/git.svg" width="46" height="46" alt="Git" title="Git" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/gitlab.svg" width="46" height="46" alt="GitLab CI/CD" title="GitLab CI/CD" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/jenkins.svg" width="46" height="46" alt="Jenkins" title="Jenkins" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/vault-light.svg" /><img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/vault.svg" width="46" height="46" alt="HashiCorp Vault" title="HashiCorp Vault" style="border-radius: 10px; margin-right: 2px;" /></picture>
    </td>
  </tr>
  <tr>
    <td><b>📦 Containers</b></td>
    <td>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/docker-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/docker.svg" width="46" height="46" alt="Docker" title="Docker" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/kubernetes.svg" width="46" height="46" alt="Kubernetes" title="Kubernetes" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/helm-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/helm.svg" width="46" height="46" alt="Helm" title="Helm" style="border-radius: 10px; margin-right: 2px;" /></picture>
    </td>
  </tr>
  <tr>
    <td><b>📈 Monitoring & logs</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/prometheus.svg" width="46" height="46" alt="Prometheus" title="Prometheus" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/alertmanager.svg" width="46" height="46" alt="Alertmanager" title="Alertmanager" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/grafana.svg" width="46" height="46" alt="Grafana" title="Grafana" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/zabbix.svg" width="46" height="46" alt="Zabbix" title="Zabbix" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/loki.svg" width="46" height="46" alt="Loki" title="Loki" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/grafana-alloy.svg" width="46" height="46" alt="Grafana Alloy" title="Grafana Alloy" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/elasticsearch.svg" width="46" height="46" alt="Elasticsearch" title="Elasticsearch" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/logstash.svg" width="46" height="46" alt="Logstash" title="Logstash" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/kibana.svg" width="46" height="46" alt="Kibana" title="Kibana" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/uptime-kuma.svg" width="46" height="46" alt="Uptime Kuma" title="Uptime Kuma" style="border-radius: 10px; margin-right: 2px;" />
    </td>
  </tr>
  <tr>
    <td><b>🌐 Web & proxy</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/nginx.svg" width="46" height="46" alt="Nginx" title="Nginx" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/apache.svg" width="46" height="46" alt="Apache" title="Apache" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/caddy.svg" width="46" height="46" alt="Caddy" title="Caddy" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/haproxy.svg" width="46" height="46" alt="HAProxy" title="HAProxy" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/cloudflare.svg" width="46" height="46" alt="Cloudflare" title="Cloudflare" style="border-radius: 10px; margin-right: 2px;" />
    </td>
  </tr>
  <tr>
    <td><b>🗄️ Databases & messaging</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/postgresql.svg" width="46" height="46" alt="PostgreSQL" title="PostgreSQL" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/mysql-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/mysql.svg" width="46" height="46" alt="MySQL" title="MySQL" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/kafka-light.svg" /><img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/kafka.svg" width="46" height="46" alt="Kafka" title="Kafka" style="border-radius: 10px; margin-right: 2px;" /></picture>
    </td>
  </tr>
  <tr>
    <td><b>🔐 Identity & security</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/keycloak.svg" width="46" height="46" alt="Keycloak" title="Keycloak" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/ldap-account-manager.png" width="46" height="46" alt="LDAP" title="LDAP" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/wazuh-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/wazuh.svg" width="46" height="46" alt="Wazuh" title="Wazuh" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/palo-alto-networks-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/palo-alto-networks.svg" width="46" height="46" alt="Palo Alto Networks" title="Palo Alto Networks" style="border-radius: 10px; margin-right: 2px;" /></picture>
    </td>
  </tr>
  <tr>
    <td><b>🛜 Networking & hardware</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/cisco.svg" width="46" height="46" alt="Cisco" title="Cisco" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/mikrotik-light.svg" /><img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/mikrotik.svg" width="46" height="46" alt="MikroTik" title="MikroTik" style="border-radius: 10px; margin-right: 2px;" /></picture>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/wireguard.svg" width="46" height="46" alt="WireGuard" title="WireGuard" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/technitium.svg" width="46" height="46" alt="Technitium DNS" title="Technitium DNS" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/netbox.svg" width="46" height="46" alt="NetBox" title="NetBox" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/network-optimizer-logo.png" width="46" height="46" alt="Network" title="Network" style="border-radius: 10px; margin-right: 2px;" />
      <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/png/hikvision.png" width="46" height="46" alt="Hikvision" title="Hikvision" style="border-radius: 10px; margin-right: 2px;" />
    </td>
  </tr>
  <tr>
    <td><b>👥 User services</b></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/nextcloud.svg" width="46" height="46" alt="Nextcloud" title="Nextcloud" style="border-radius: 10px; margin-right: 2px;" />
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/mattermost-light.svg" /><img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/mattermost.svg" width="46" height="46" alt="Mattermost" title="Mattermost" style="border-radius: 10px; margin-right: 2px;" /></picture>
    </td>
  </tr>
</table>

---

### 🤝 CONTACT
<p align="left">
  <a href="mailto:danildoom9@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <a href="mailto:latesh18@ukr.net">
    <img src="https://img.shields.io/badge/latesh18%40ukr.net-0057B7?style=for-the-badge" alt="Email latesh18@ukr.net" />
  </a>
  <a href="https://t.me/asinnoy" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</p>
