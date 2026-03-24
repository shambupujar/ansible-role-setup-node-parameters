# Ansible Role: Setup Node Parameters

Tunes Linux system parameters for optimal node performance: transparent huge pages, swap, file limits, and cache pressure.

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `huge_pages_setting` | `never` | Transparent huge pages setting |
| `swappiness_factor` | `10` | Kernel swappiness value |
| `cache_pressure_factor` | `50` | VFS cache pressure value |
| `swap_size` | `8G` | Swap file size |

## Example Playbook

```yaml
- hosts: servers
  roles:
    - role: setup-node-parameters
      vars:
        swap_size: 16G
        swappiness_factor: 10
```

## License

MIT
