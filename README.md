# mempalace-mesh

> Run your MemPalace on a GPU server, access it from anywhere.

GPU server on your beefy machine, thin proxy on every other machine, connected via Tailscale mesh VPN.

## Architecture

```
                          Tailscale Mesh (100.x.x.x)
                                    |
          +-------------------------+-------------------------+
          |                         |                         |
  +-------+--------+     +---------+-------+     +-----------+------+
  |  MacBook (M1)  |     |  Work PC (WSL)  |     |  Any new machine |
  |  Claude Code   |     |  Claude Code    |     |  Claude Code     |
  |  mcp_proxy.py  |     |  mcp_proxy.py   |     |  mcp_proxy.py    |
  +-------+--------+     +---------+-------+     +-----------+------+
          |                         |                         |
          |    HTTP + Bearer Token  |                         |
          +-------------------------+-------------------------+
                                    |
                          +---------+---------+
                          |  GPU Server       |
                          |  (phobic-overlord) |
                          |                   |
                          |  FastAPI + uvicorn|
                          |  mempalace serve  |
                          |  NVIDIA CUDA      |
                          |  Port 8420        |
                          +-------------------+
```

**How it works:**

1. `mempalace serve` runs a FastAPI HTTP server on the GPU machine, wrapping all MCP tools as REST endpoints
2. Each client machine runs `mcp_proxy.py` -- a thin MCP-to-HTTP bridge that Claude Code talks to
3. Tailscale provides the encrypted mesh network (WireGuard under the hood) so all machines see each other at stable 100.x.x.x IPs
4. Bearer token auth protects every request

## Prerequisites

- A machine with a GPU (NVIDIA recommended -- 3-6x speedup over CPU)
- Tailscale account (free tier works, supports up to 100 devices)
- Python 3.9+ on all machines
- Claude Code on client machines

## Server Setup (Windows / PowerShell)

### 1. Install Tailscale

```powershell
winget install Tailscale.Tailscale
& "C:\Program Files\Tailscale\tailscale.exe" up
& "C:\Program Files\Tailscale\tailscale.exe" ip -4
# Note your 100.x.x.x IP -- this is permanent
```

### 2. Install mempalace-gpu

```powershell
git clone https://github.com/phobicdotno/mempalace-gpu.git
cd mempalace-gpu
pip install -e ".[serve]"
```

**GOTCHA: pip installs to user site-packages.** If you need system-wide (required for NSSM service), install explicitly to the system Python:

```powershell
C:\Python313\python.exe -m pip install fastapi "uvicorn[standard]" httpx click
```

### 3. Generate auth token

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Save this token -- you'll need it on every client machine.

### 4. Fix palace path (if migrating from WSL)

Config lives at `~/.mempalace/config.json`. It must point to a Windows path:

```json
{
  "palace_path": "C:/Users/YOUR_USER/.mempalace/palace"
}
```

**NOT** the WSL path `/home/user/.mempalace/palace`. If this is wrong, mempalace will silently create an empty palace and you'll think your data is gone.

### 5. Test manually first

```powershell
mempalace serve --port 8420 --token YOUR_TOKEN --device cuda
```

Verify it works:

```powershell
curl http://localhost:8420/health
# {"status":"ok","version":"3.2.0"}
```

### 6. Install as Windows Service (NSSM)

[NSSM](https://nssm.cc/) lets you run any executable as a Windows service that auto-starts on boot.

```powershell
winget install NSSM.NSSM

nssm install MemPalace "C:\Python313\Scripts\mempalace.exe" "serve --port 8420 --token YOUR_TOKEN --device cuda"
nssm set MemPalace AppRestartDelay 5000
nssm set MemPalace AppStdout C:\Users\YOUR_USER\.mempalace\server.log
nssm set MemPalace AppStderr C:\Users\YOUR_USER\.mempalace\server.log
nssm set MemPalace AppEnvironmentExtra "MEMPALACE_PALACE_PATH=C:/Users/YOUR_USER/.mempalace/palace" "HOME=C:/Users/YOUR_USER"
nssm start MemPalace
```

**Why the environment variables?** NSSM runs as the SYSTEM user, which has no home directory and can't see per-user pip packages. Setting `HOME` tells mempalace where `~/.mempalace` is. Setting `MEMPALACE_PALACE_PATH` is the explicit override.

### 7. Verify the service

```powershell
nssm status MemPalace
# Should say: SERVICE_RUNNING

curl http://localhost:8420/health
```

## Server Setup (Linux / systemd)

Same steps 1-5 as above, adapted for Linux paths. Then create a systemd unit:

```ini
# /etc/systemd/system/mempalace.service
[Unit]
Description=MemPalace GPU Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=YOUR_USER
Environment="HOME=/home/YOUR_USER"
Environment="MEMPALACE_PALACE_PATH=/home/YOUR_USER/.mempalace/palace"
ExecStart=/home/YOUR_USER/.local/bin/mempalace serve --port 8420 --token YOUR_TOKEN --device cuda
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mempalace
sudo systemctl status mempalace
```

## Client Setup (Mac, Linux, WSL)

### Step 1: Install Tailscale

**Mac:** <https://tailscale.com/download/macos> (App Store or standalone)

**Linux/WSL:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

**Note on WSL:** WSL shares the Windows host's Tailscale network. If Tailscale is already running on Windows, WSL can reach all Tailscale IPs without installing Tailscale inside WSL.

### Step 2: Verify connectivity

```bash
# Use the Tailscale IP from server step 1
ping YOUR_SERVER_TAILSCALE_IP

curl http://YOUR_SERVER_TAILSCALE_IP:8420/health
# Should return: {"status":"ok","version":"3.2.0"}
```

If using Tailscale MagicDNS, the machine name works too:

```bash
curl http://phobic-overlord:8420/health
```

### Step 3: Install Python packages

```bash
# Ubuntu 24.04+ (PEP 668 -- "externally-managed-environment")
pip install --break-system-packages mempalace-gpu httpx

# Mac with conda/brew python, or older Ubuntu
pip install mempalace-gpu httpx
```

### Step 4: Install the MCP proxy

The proxy module isn't on PyPI yet. Curl it directly from the repo:

```bash
curl -s https://raw.githubusercontent.com/phobicdotno/mempalace-gpu/main/mempalace/mcp_proxy.py \
  -o "$(python3 -c "import mempalace; print(mempalace.__path__[0])")/mcp_proxy.py"
```

Verify it installed:

```bash
python3 -c "from mempalace.mcp_proxy import main; print('OK')"
```

### Step 5: Register with Claude Code

```bash
claude mcp add mempalace-remote -s user \
  -e MEMPALACE_REMOTE_URL=http://YOUR_SERVER_TAILSCALE_IP:8420 \
  -e MEMPALACE_TOKEN=YOUR_TOKEN \
  -- python3 -m mempalace.mcp_proxy
```

This registers the proxy as an MCP server at user scope, so it's available in all projects.

### Step 6: Verify

Launch Claude Code and run `/mcp`. Confirm `mempalace-remote` shows as connected with all tools listed.

## Troubleshooting

Every one of these was hit during real setup. Solutions are tested.

### 1. "No module named 'click'"

uvicorn depends on click. If you installed uvicorn to the system Python but click went to user site-packages:

```bash
pip install click
# Or on Windows:
C:\Python313\python.exe -m pip install click
```

### 2. "externally-managed-environment" (PEP 668)

Ubuntu 24.04+ refuses bare `pip install`. Fix:

```bash
pip install --break-system-packages mempalace-gpu httpx
```

Or use a venv if you prefer, but then adjust the Claude Code MCP command to use the venv's Python.

### 3. "No palace found" -- pointing to SYSTEM profile

NSSM runs as SYSTEM, so `~` resolves to `C:\Windows\system32\config\systemprofile`. Set the environment variables:

```powershell
nssm set MemPalace AppEnvironmentExtra "MEMPALACE_PALACE_PATH=C:/Users/YOUR_USER/.mempalace/palace" "HOME=C:/Users/YOUR_USER"
nssm restart MemPalace
```

### 4. "Invalid token"

The token was literally set as `YOUR_TOKEN_HERE` instead of the actual hex string. Double-check the NSSM service arguments:

```powershell
nssm edit MemPalace
```

### 5. SERVICE_PAUSED

NSSM service crashed too many times and paused itself. Nuclear option:

```powershell
nssm stop MemPalace
nssm remove MemPalace confirm
# Then reinstall from step 6
```

### 6. Embedding function conflict (ValueError)

```
ValueError: expected ONNX embedding function, got SentenceTransformer
```

This happens when the palace was created with one embedding backend and you're opening it with another. The mempalace-gpu fork includes a fallback that handles this -- make sure you're on the latest version.

### 7. "No module named 'mempalace.mcp_proxy'"

The proxy isn't published to PyPI yet. You need to manually curl it:

```bash
curl -s https://raw.githubusercontent.com/phobicdotno/mempalace-gpu/main/mempalace/mcp_proxy.py \
  -o "$(python3 -c "import mempalace; print(mempalace.__path__[0])")/mcp_proxy.py"
```

### 8. OneDrive + SQLite = corruption

Cloud sync filesystems (OneDrive, Dropbox, iCloud Drive) break SQLite's file locking. If your palace directory is inside a synced folder, copy it to a local path first:

```powershell
xcopy /E /I "C:\Users\YOU\OneDrive\.mempalace\palace" "C:\Users\YOU\.mempalace\palace"
```

Then update `MEMPALACE_PALACE_PATH` to point to the local copy.

### 9. MCP "failed to reconnect"

Usually means the proxy module isn't installed or the Python path is wrong. Test directly:

```bash
python3 -c "from mempalace.mcp_proxy import main; print('OK')"
```

If that fails, redo step 4 of client setup.

### 10. pip installs to wrong Python

On Windows with multiple Python versions, `pip` might target the wrong one. Always use the explicit path:

```powershell
C:\Python313\python.exe -m pip install mempalace-gpu
C:\Python313\python.exe -m pip install fastapi "uvicorn[standard]" httpx click
```

## Tailscale FAQ

**Are the IPs permanent?**
Yes. Tailscale assigns stable 100.x.x.x IPs that persist across reboots. They only change if you remove and re-add the device.

**Can I use machine names instead of IPs?**
Yes. Tailscale MagicDNS lets you `ping phobic-overlord` instead of `ping 100.x.y.z`. Enable it in the Tailscale admin console under DNS.

**Does WSL need its own Tailscale?**
No. WSL shares the Windows host's Tailscale network. If Tailscale runs on Windows, WSL can reach all Tailscale IPs automatically.

**What about the free tier?**
Free tier supports up to 100 devices and 3 users. More than enough for a personal mesh.

**Is traffic encrypted?**
Yes. Tailscale uses WireGuard encryption for all traffic between nodes. The bearer token in mempalace adds application-level auth on top.

## Performance Notes

| Backend | Speed vs CPU | CPU Usage | Notes |
|---------|-------------|-----------|-------|
| NVIDIA CUDA | 3-6x faster | Low | Best option for dedicated GPU server |
| Apple MPS | 2x SLOWER wall-clock | 12x less CPU | Good for background mining on Mac |
| CPU | Baseline | High | Default on Apple Silicon |

- Device auto-detection: CUDA if available, otherwise CPU
- Apple MPS must be explicitly enabled with `--device mps` (slower wall-clock but frees CPU)
- Benchmarks: <https://github.com/phobicdotno/mempalace-gpu/blob/main/benchmarks/apple_m1_results.md>

## Adding a new machine

Once the server is running, adding another machine takes about 2 minutes:

1. Install Tailscale on the new machine
2. `pip install mempalace-gpu httpx`
3. Curl the mcp_proxy.py (step 4 above)
4. `claude mcp add mempalace-remote ...` (step 5 above)
5. Done. Same palace, same knowledge, new machine.

## Related

- [mempalace](https://github.com/milla-jovovich/mempalace) -- upstream project
- [mempalace-gpu](https://github.com/phobicdotno/mempalace-gpu) -- GPU-accelerated fork with HTTP server and embedding fallback

## License

MIT. See [LICENSE](LICENSE).
