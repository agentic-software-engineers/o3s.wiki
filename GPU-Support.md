NVIDIA GPU passthrough requires the NVIDIA Container Toolkit on the Docker host.

**(Host)** Add the cage's GPU reservation block, under `deploy.resources`:

```bash
nano .devcontainer/compose.yaml
```

```yaml
reservations:
  devices:
    - driver: nvidia
      count: all
      capabilities: [gpu]
```

**(VSCode)** Then rebuild:

```
Dev Containers: Rebuild and Reopen in Container
```

**See also**: [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

<details>
<summary><b>WSL2</b></summary>

1. **(Windows)** Install the NVIDIA GPU driver, which carries WSL2 support.

2. **(WSL)** Install the Container Toolkit in the Linux guest.

3. Confirm the GPU shows up on each layer:

   ```bash
   nvidia-smi
   ```

</details>
