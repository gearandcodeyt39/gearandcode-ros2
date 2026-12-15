# Install ROS 2 Jazzy Jalisco on Ubuntu 24.04

[![Video](https://youtu.be/UsU-Ao3Be-E?si=IGWKgid9YGVMODnG)](PASTE-YOUR-VIDEO-LINK)

Commands for the [GearAndCode video](https://youtu.be/UsU-Ao3Be-E?si=IGWKgid9YGVMODnG), based on the [official ROS 2 guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).

## Requirements

- Ubuntu 24.04 (Noble Numbat), amd64 or arm64
- A user with `sudo` access and an internet connection

## 1. Set the locale

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify
```

## 2. Enable the Universe repository

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

## 3. Add the ROS 2 apt repository

```bash
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

## 4. Install ROS 2 Jazzy

```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-jazzy-desktop
```

`ros-jazzy-desktop` includes ROS, RViz, demos and tutorials. For a setup without GUI tools, install `ros-jazzy-ros-base` instead.

### Development tools (optional)

Needed if you plan to build your own packages.

```bash
grep Suites /etc/apt/sources.list.d/ubuntu.sources
```

The `Suites:` line should include `noble-updates` and `noble-backports`. If it doesn't, edit the file so it reads `Suites: noble noble-updates noble-backports`, then run `sudo apt clean && sudo apt update && sudo apt full-upgrade -y`.

```bash
sudo apt update && sudo apt install ros-dev-tools
```

## 5. Set up the environment

```bash
source /opt/ros/jazzy/setup.bash
```

To load ROS 2 automatically in every new terminal (run once):

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

## 6. Test the installation

Terminal 1:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
```

The talker prints `Publishing` and the listener prints `I heard`. Press `Ctrl+C` to stop.

## Common problems

| Problem | Fix |
|---|---|
| `ros2: command not found` | Run `source /opt/ros/jazzy/setup.bash` |
| `Unable to locate package ros-jazzy-desktop` | Check you are on Ubuntu 24.04, repeat step 3, then `sudo apt update` |
| Dependency conflicts with `ros-dev-tools` | Add `noble-updates` and `noble-backports` as shown in step 4 |

## Uninstall

```bash
sudo apt remove '~nros-jazzy-*' && sudo apt autoremove
sudo apt remove ros2-apt-source
sudo apt update && sudo apt autoremove
```

## Credits

Jazzy Jalisco artwork by Open Robotics, [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), from [ros-infrastructure/artwork](https://github.com/ros-infrastructure/artwork). ROS is a trademark of Open Robotics. This is an independent tutorial.
