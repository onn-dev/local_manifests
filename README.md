# onn-dev local manifests

Local manifests for building LineageOS for onn devices.

## onn 8.1" Core (t305a)

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --no-clone-bundle
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/t305a.xml https://raw.githubusercontent.com/onn-dev/local_manifests/refs/heads/lineage-24.0/t305a.xml
repo sync
source build/envsetup.sh
lunch lineage_t305a-cp2a-userdebug
m bacon
```

`vendor/onn/t305a` is private. Without access, remove it from the manifest and
extract the proprietary files from a stock dump with
`device/onn/t305a/extract-files.py`.
