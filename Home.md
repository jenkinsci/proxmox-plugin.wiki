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
### datacenterNode - Datacenter Node
The proxmox server node to use

### virtualMachineId - Virtual Machine
The virtual machine identifier on Proxmox node

### snapshotName - Revert Snapshot
The snapshot to revert the virtual machine too when it is started. 

### startVM - Start Virtual Machine
The virtual machine will be started once the snapshot has been reverted. (Useful if the snapshot did not include RAM - and won't therefore be reverted in a running state).

### revertPolicy - Revert policy
Snapshot revert can be done after every vm launch (connect etc.) or before every job.
 * AFTER_CONNECT: After connect to the virtual machine
 * BEFORE_JOB: Before every job executing on the virtual machine

### startupWaitingPeriodSeconds - Startup Idle
Time to wait after revert before connect to virtual machine

### numExecutors - # of executors
The maximum number of concurrent builds that Jenkins may perform on this node.

A good value to start with would be the number of CPU cores on the machine. Setting a higher value would cause each build to take longer, but could increase the overall throughput. For example, one build might be CPU-bound, while a second build running at the same time might be I/O-bound — so the second build could take advantage of the spare I/O capacity at that moment.

Agents (nodes that are not the built-in node) must have at least one executor. To temporarily prevent any builds from being executed on an agent, use the Mark this node temporarily offline button on the agent's page.

For the built-in node, set the number of executors to zero to prevent it from executing builds locally on the controller. Note: The built-in node will always be able to run flyweight tasks including Pipeline's top-level task.

### remoteFS - Remote FS root
An agent needs to have a directory dedicated to Jenkins. Specify the path to this directory on the agent. It is best to use an absolute path, such as /var/jenkins or c:\jenkins. This should be a path local to the agent machine. There is no need for this path to be visible from the controller.

Agents do not maintain important data; all job configurations, build logs and artifacts are stored on the controller, so it would be possible to use a temporary directory as the agent root directory.
However, by giving an agent a directory that is not deleted after a machine reboot, for example, the agent can cache data such as tool installations, or build workspaces. This prevents unnecessary downloading of tools, or checking out source code again when builds start to run on this agent again after a reboot.

If you use a relative path, such as ./jenkins-agent, the path will be relative to the working directory provided by the Launch method.

    For launchers where Jenkins controls starting the agent process, such as SSH, the current working directory will typically be consistent, e.g. the user's home directory.
    For launchers where Jenkins has no control over starting the agent process, such as inbound agents launched from the command line, the current working directory may change between launches of the agent and use of a relative path may prove problematic.
    The principal issue encountered when using relative paths with inbound launchers is the proliferation of stale workspaces and tool installation on the agent machine. This can cause disk space issues.

### labelString - Labels
Labels (or tags) are used to group multiple agents into one logical group.

For example, if you have multiple Windows agents and you have a job that must run on Windows, then you could configure all your Windows agents to have the label windows, and then tie that job to this label.
This would ensure that your job runs on one of your Windows agents, but not on any agents without this label.

Labels do not necessarily have to represent the operating system on the agent; you can also use labels to note the CPU architecture, or that a certain tool is installed on the agent.

Multiple labels must be separated by a space. For example, windows docker would assign two labels to the agent: windows and docker.

Labels may contain any non-space characters, but you should avoid special characters such as any of these: !&|<>(), as other Jenkins features allow for defining label expressions, where these characters may be used.

