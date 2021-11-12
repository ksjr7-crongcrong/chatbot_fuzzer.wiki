# running 중인 컨테이너의 portforward 설정을 변경하고 싶을 때
```bash
docker stop ${container_name}
docker commit ${container_name} ${backup_name}
docker run -p ${host}:${container} ${backup_name}
```
# 컨테이너의 이름을 변경하고 싶을 때
```bash
docker rename ${before} ${after}
```