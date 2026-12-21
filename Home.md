Welcome to the gstreamer-rockchip-build-debian wiki!

# Build

```
docker run --privileged --rm tonistiigi/binfmt --install all
./build.sh
```

# Install

```
dpkg -i ./debs/*.deb
apt install -f
```
