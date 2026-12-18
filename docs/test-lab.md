# Test lab: NixOS, Docker Swarm and LDAP

A separate test setup for trying ideas without touching the main cluster.

- **NixOS:** the whole machine configuration is declared in files, so a server can be rebuilt the same way every time.
- **Docker Swarm:** a simpler orchestrator than Kubernetes, useful for comparing the two.
- **LDAP:** central user accounts for the lab machines.

```mermaid
flowchart LR
    ldap["LDAP directory"] --> m1["NixOS manager"]
    ldap --> m2["NixOS storage node"]
    m1 --- m2
    m1 --> svc["Swarm services"]
```

## Planned

- **Wazuh** for security monitoring, starting with an agent on my notebook.
