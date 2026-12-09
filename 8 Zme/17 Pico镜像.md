[Arm](https://gitlab.weilaibuyuan.com/teleocontrol/pico_builds/-/tree/arm)
[Amd](https://gitlab.weilaibuyuan.com/teleocontrol/pico_builds/-/tree/x86)
#### 构建镜像
```shell
docker build \
  --platform linux/amd64 --progress=plain \
  --ssh default \
  --secret id=git_known_hosts,src="$HOME/.ssh/known_hosts" \
  -t ros_humble_xr_zme_amd64:2.0.1 .
  
docker build --no-cache --pull \
  --platform linux/arm64 --progress=plain \
  --ssh default \
  --secret id=git_known_hosts,src="$HOME/.ssh/known_hosts" \
  -t ros_humble_xr_zme_arm64:2.0.0 .
# --no-cache 不要重用任何构建缓存
# --pull 强制构建器检查并拉取基础镜像的最新版本



mkdir -p /home/zme/xr_script
docker create --name xr_scripts_export ros_humble_xr_zme_x86:2.0.0
docker cp xr_scripts_export:/projects/scripts/. /home/zme/xr_scripts/
docker rm xr_scripts_export

docker run -d --name xr_test \
  --init --restart unless-stopped --stop-timeout 10 \
  --network host \
  --mount type=volume,source=pico-glog,target=/var/log/glog \
  --mount type=bind,source=/home/zme/xr_scripts,target=/projects/scripts \
  --log-opt max-size=100m --log-opt max-file=3 \
  -v /home/zme/logs/pico_logs:/home/zme/logs/pico_logs \
  -v /home/zme/robot_config/system_config/zme_robot/cyclonedds_config:/projects/cyclonedds_config \
  ros_humble_xr_zme_x86:2.0.0
  
mkdir -p /home/zme/xr_script
docker create --name xr_scripts_export ros_humble_xr_zme:2.0.0
docker cp xr_scripts_export:/projects/scripts/. /home/zme/xr_scripts/
docker rm xr_scripts_export
docker run -d --name xr \
  --init --restart unless-stopped --stop-timeout 10 \
  --network host \
  --mount type=volume,source=pico-glog,target=/var/log/glog \
  --mount type=bind,source=/home/zme/xr_scripts,target=/projects/scripts \
  --log-opt max-size=100m --log-opt max-file=3 \
  -v /home/zme/logs/pico_logs:/home/zme/logs/pico_logs \
  -v /home/zme/robot_config/system_config/zme_robot/cyclonedds_config:/projects/cyclonedds_config \
  ros_humble_xr_zme:2.0.0
  
# 拉取最新模拟器，并注册到宿主机。
docker run --pull=always --privileged --rm \
  tonistiigi/binfmt --install arm64
docker restart xr_test

# 查看两个服务的状态、PID 和脚本路径
xrctl status

# 单独查看状态
xrctl status xr
xrctl status tele

# 重启 1start_xr.sh
xrctl restart xr

# 重启 2start_tele.sh
xrctl restart tele

# 重启两个服务
xrctl restart all


git clone --depth 1 --branch x64 --single-branch \
  git@gitlab.weilaibuyuan.com:teleocontrol/pico_tele_zme_x86.git /src/projects

```
