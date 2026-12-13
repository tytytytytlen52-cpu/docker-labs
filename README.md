# docker-labs

compose configs for running android and test environments in docker

## start

docker compose up -d

## connect

adb connect localhost:5555
scrcpy -s localhost:5555

notes:
- requires binder and ashmem kernel modules enabled on host linux
- data volume persists user apps and settings across restarts
