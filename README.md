# Lapers

DevOps engineer. Infrastructure and edge systems.

I build the parts between a sensor or camera and the dashboard someone checks in the morning:
edge devices, the link to the cloud, and the monitoring that says when either one breaks.
Electronics background, so I read a datasheet as comfortably as a Terraform plan.

> [!NOTE]
> **Currently:** edge systems and computer vision. Personal projects: a self-hosted password manager (Rust, Flutter).

## What I build

- **Edge to cloud.** ESP32 and Raspberry Pi nodes (BLE, Zigbee), data into PostgreSQL/Timescale, shown in Grafana.
- **Infrastructure as code.** Proxmox clusters, Terraform and Ansible, WireGuard networks and nftables rules that can be reviewed in a diff.
- **Computer vision.** OpenCV, PyTorch and YOLO; synthetic training data when real samples are rare.

## How I work

- Every failure report names the task, the item and the recent events, so a bug rarely needs a debugger.
- An alert asks for an action, or it is not sent.
- Build on the laptop, ship the finished artifact: no source code on servers.

## Stack by depth

| Depth | Tools |
|---|---|
| Daily | Terraform, Ansible, Docker, Proxmox, WireGuard, nftables, Prometheus, Grafana, Loki, PostgreSQL, Python, Bash |
| Solid | Rust, C++, AWS, GitLab CI, GitHub Actions, PyTorch, OpenCV, Flutter, ESP32, Raspberry Pi |

<details>
<summary>Also worked with</summary>

Azure, Kubernetes, CloudFormation, Jenkins, ELK, Zabbix, Java

</details>

## Elsewhere

[lemb.tech](https://lemb.tech)
