# ROCm Setup for RX 5700 XT on Ubuntu 20.04 (Focal)

This guide documents how to install and configure **ROCm 5.2.5** on **Ubuntu 20.04.6 LTS** for the **AMD RX 5700 XT (Navi10 / gfx1010)** GPU.  
⚠️ Note: Navi10 GPUs (like RX 5700 XT) are not fully supported in ROCm. Workarounds are required.

---

## Requirements
- Ubuntu **20.04.6 LTS** (x86_64)
- AMD RX 5700 XT GPU (gfx1010, Navi10)
- Internet access

---

## Step 1. Remove old AMDGPU / ROCm repositories
If you previously tried installing older ROCm/AMDGPU repos:

```bash
sudo rm -f /etc/apt/sources.list.d/amdgpu*.list
sudo rm -f /etc/apt/sources.list.d/rocm*.list
sudo apt update
```

## Step 2. Install amdgpu-install package
```bash
sudo apt install wget gnupg2 software-properties-common -y
wget -qO - https://repo.radeon.com/rocm/rocm.gpg.key | sudo apt-key add -
echo 'deb [arch=amd64] https://repo.radeon.com/rocm/apt/5.2.5 ubuntu main' | sudo tee /etc/apt/sources.list.d/rocm.list
```

## Step 3. Install ROCm (without DKMS kernel driver)
We only install the ROCm compute stack, not the full AMDGPU proprietary driver.
```bash
sudo amdgpu-install --usecase=rocm,hip --no-dkms -y
```
This installs:
- ROCm runtime & libraries
- HIP runtime
- Utilities like rocminfo, rocm-smi

## Step 4. Add user permissions
```bash
sudo usermod -aG render,video $USER
```
Reboot to apply:
```bash
sudo reboot
```

## Step 5. Workaround for RX 5700 XT
Navi10 (gfx1010) is not officially supported. To make ROCm apps recognize the GPU, set:
```bash
echo 'export HSA_OVERRIDE_GFX_VERSION=10.3.0' >> ~/.bashrc
source ~/.bashrc
```

## Step 6. Verify installation
Check ROCm tools:
```bash
/opt/rocm/bin/rocminfo
/opt/rocm/bin/rocm-smi
```
Expected: GPU info and temperature/fan stats.

## Step 7. Test with PyTorch (optional)
Install ROCm-enabled PyTorch:
```bash
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/rocm5.2
```
Test in Python:
```bash
import torch

print("PyTorch HIP version:", torch.version.hip)
print("GPU available:", torch.cuda.is_available())
print("GPU name:", torch.cuda.get_device_name(0))
```
## Notes
- RX 5700 XT (Navi10) is experimental on ROCm. Some frameworks may throw:
  ```pgsql
  no binary for gpu
  ```
  Setting HSA_OVERRIDE_GFX_VERSION=10.3.0 usually fixes this.
- For ML/AI workloads like Stable Diffusion, this workaround is often required.

## Verifikasi Instalasi ROCm
Cek apakah ROCm sudah mengenali perangkat:
```bash
/opt/rocm/bin/rocminfo
```
Contoh output (ringkasan):
```yaml
Agent 2
  Name:                    gfx1030
  Marketing Name:          AMD Radeon RX 5700 XT
  Vendor Name:             AMD
  Device Type:             GPU
  ISA Info:
    Name: amdgcn-amd-amdhsa--gfx1030
```
Jika RX 5700 XT sudah muncul, artinya ROCm berhasil mendeteksi GPU.

## Monitoring GPU (rocm-smi)
Untuk melihat status GPU:
```bash
/opt/rocm/bin/rocm-smi
```
⚠️ Catatan untuk RX 5700 XT (Navi10 / gfx1030):
- ROCm support masih eksperimental.
- rocminfo bekerja normal (GPU terdeteksi).
- rocm-smi mungkin gagal dengan error seperti:
```vbnet
Failed to get "domain" property from properties files for kfd node 1.
ROCm SMI returned 8
```
Hal ini normal karena fitur monitoring/power management belum sepenuhnya didukung di seri ini.
