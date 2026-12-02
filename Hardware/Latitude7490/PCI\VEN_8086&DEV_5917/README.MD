
# Intel UHD Graphics 620 — Windows 8.1 Driver Modification

**ProjectGPU2015 | Hardware-specific compatibility guide**

> [!IMPORTANT]
> Folder of this device with the same GPU only.
>
> Compatibility with other devices is not guaranteed, even if they use the same GPU.

## 1. Hardware Information

| Item | Information |
|---|---|
| Reference device | Dell Latitude 7490 |
| Reference CPU | Intel Core i7 8th Generation |
| Graphics | Intel UHD Graphics 620 |
| Hardware ID | `PCI\VEN_8086&DEV_5917` |
| Original driver | Intel 22.20.16.4691 |
| INF filename | `igdlh64.inf` |
| Target OS | Windows 8.1 x64, Windows 10 Technical Preview|

## 2. Requirements

- Windows 8.1 x64.
- Original Intel Graphics Driver 22.20.16.4691.
- A text editor.
- Modified INF instructions or pre-patched INF.
- A backup of the original driver package.

This project does not redistribute complete Intel driver packages. Obtain the original package separately.

## 3. Manual INF Modification (Recommended)

**INF file:** `igdlh64.inf`

### Step 1 - Add the hardware ID

Locate the following section:

```ini
[IntelGfx.NTamd64.6.3]
```

Add the following entry inside the appropriate device list:

```ini
%iKBLULTGT2R% = iKBLD_w10, PCI\VEN_8086&DEV_5917
```

### Step 2 - Modify the DirectX settings

Locate:

```ini
[iKBLD_w10]
```

Find:

```ini
AddReg = igfx_SoftwareDX12Settings
```

Replace it with:

```ini
AddReg = igfx_SoftwareDX11Settings
```

### Step 3 - Save the modification

Save the modified INF file and keep the original INF separately.

**Important:** These modifications are documented for driver version 22.20.16.4691. Other driver versions may require different modifications.

## 4. Pre-patched INF

> [!CAUTION]
> **NOT RECOMMENDED**

A pre-patched INF may be provided as a convenience option.

Manual modification is preferred because users can inspect and understand the changes themselves.

Potential disadvantages:

- May not match a different original driver version.
- May contain hardware-specific assumptions.
- Can make troubleshooting more difficult.
- Compatibility with other devices is not guaranteed.

Only use a pre-patched INF when its driver version and compatibility have been verified.

## 5. Replacing the INF with the Original One

If you want to restore the original INF quickly:

1. Locate the extracted Intel driver package.
2. Find your original backup of `igdlh64.inf`.
3. Replace the modified INF with the original file.
4. Keep both versions separately labelled.

If the modified driver is already installed, replacing the package file alone does not necessarily restore the installed driver. Use Device Manager or your prepared recovery method when necessary.

## 6. Driver Installation and Verification

After applying the modification:

- Follow the appropriate Windows driver-signing requirements.
- Install the driver using the documented procedure.
- Restart Windows if required.
- Check Device Manager for installation errors.
- Verify the installed driver version.
- Test display output and graphics acceleration.

Successful installation does not guarantee that every graphics feature works.

## 7. Compatibility Notes

- Primary target: Windows 8.1 x64 and Windows 10 Technical Preview if your hardware don't support old GPU for early Windows 10.
- Reference GPU: Intel UHD Graphics 620.
- Reference driver: 22.20.16.4691.
- Other devices require independent testing.
- OEM-specific differences may affect compatibility.
- Other Intel GPU generations are outside this guide's scope.

## 8. Disclaimer

This is an unofficial community modification.

ProjectGPU2015 is not affiliated with, endorsed by, or supported by Intel Corporation or Microsoft Corporation.

Original Intel driver components remain subject to their respective licenses.

Use modified drivers at your own risk. Keep original driver files and prepare a recovery method before testing.

---

**ProjectGPU2015 - Keeping older Windows graphics alive.**
