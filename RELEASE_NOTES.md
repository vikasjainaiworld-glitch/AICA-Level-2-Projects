## PPM demo v0.1 (Windows)

An offline, encrypted family portfolio manager. This is a **demo build**: it opens a demo vault with a made-up family. Please use synthetic data only.

**Download:** `PPM-Windows-v0.1-demo.zip` (about 69 MB). Extract it and run `ppm\ppm.exe`. No installation, Python or internet needed.

**Check the download (optional):**
```powershell
Get-FileHash .\PPM-Windows-v0.1-demo.zip -Algorithm SHA256
```
It must match `SHA256SUMS.txt`:
`fd025dfe05838f0f34834f2b258537d9431068adfe2b25273b1f1fa0133b82f9`

**First run:** Windows may show "Windows protected your PC" because the app isn't code-signed yet. Click **More info → Run anyway**.

**Requirements:** Windows 10 or 11, 64-bit, about 200 MB of disk space.

See **USER_MANUAL.md** in the repository for step-by-step instructions and a walk-through using the sample data.
