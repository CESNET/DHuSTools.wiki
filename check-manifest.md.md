# Check Manifest Script

## Introduction

This is a simple script that downloads a Sentinel product archive (ZIPped SAFE format) as stored in a DHuS instance and compares its manifest to the actual contents of the product. The purpose of the tool is to confirm suspicions. It is not primarily intended for carpet-checking of whole databases although that is also possible.

## Principle
The script downloads the whole product, extracts the manifest, uses standard `zip` to list the contents of the archive, and compares the manifest to the list with `diff`.

**Note that by default the script only looks for differences in the `GRANULE` directory.** This may be suppressed with argument `-G`.

## Installation

Use the current version of the script from GitHub. Either:
```
git clone https://github.com/CESNET/DHuSTools.git
cd DHuSTools
```
or
```
wget https://github.com/CESNET/DHuSTools/raw/master/check-manifest.sh
chmod +x check-manifest.sh
```
## Usage

The `check-manifest.sh` script requires specification of the remote product you wish to check. You may specify it in multiple ways:
1. Plain download URL for the product
```
./check-manifest.sh https://dhr1.cesnet.cz/odata/v1/Products('4f6b94a0-d222-49dd-8407-76887e557344')/\$value
```
2. DHuS endpoint and product ID
```
./check-manifest.sh https://dhr1.cesnet.cz 4f6b94a0-d222-49dd-8407-76887e557344
```
3. DHuS endpoint and product *title*
```
./check-manifest.sh https://dhr1.cesnet.cz S2B_MSIL2A_20181031T101139_N0206_R022_T33UVR_20181031T122100
```

It also requires authentication details for the target DHuS instance. You may either use a `.netrc` file or specify your username and password with option `-u`.

## Support

The tool is supported by CESNET, the Czech DataHub Relay. Use [GitHub Issues](https://github.com/CESNET/DHuSTools/issues) to report problems, suggestions, or ask for support.
