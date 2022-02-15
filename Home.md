# Jenkins Proxmox Plugin

Use Proxmox virtual machines as slaves in Jenkins

## Configuration from Web Interface

### Datacenter cloud
To add a new Proxmox datacenter cloud, click on "Manage Jenkins" then "Configure System". In the "Cloud" section click "Add cloud" and select "Datacenter".

### Virtual machine slaves
To add slaves click on "Manage Jenkins" then "Manage Nodes". Select the node type "Slave virtual machine running on a Proxmox datacenter." and enter a name for the node.

## Configuration as Code

```yaml
jenkins:
  systemMessage: "Hello World"
  agentProtocols:
    - "JNLP4-connect"
  clouds:
    - datacenter:
        hostname: "company-proxmox"
        ignoreSSL: true
        password: "proxmox-pass"
        realm: "pve"
        username: "proxmox-user"
  nodes:
    - virtualMachineSlave:
        datacenterDescription: "proxmox-user@pve - company-proxmox"
        datacenterNode: "proxmox-node"
        launcher:
          jnlp
        labelString: "proxmox-label"
        mode: EXCLUSIVE
        name: "proxmox-vm"
        numExecutors: 1
        remoteFS: "/home/jenkins"
        retentionStrategy:
          demand:
            idleDelay: 1
            inDemandDelay: 0
        revertPolicy: BEFORE_JOB
        snapshotName: "proxmox-snapshot"
        startVM: true
        startupWaitingPeriodSeconds: 60
        virtualMachineId: 42
```

## Proxmox node configuration options