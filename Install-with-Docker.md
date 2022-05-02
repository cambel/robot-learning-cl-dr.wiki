### 1) Install dependencies:

- **Docker**: https://docs.docker.com/engine/install/ubuntu/
- **Docker Compose**: https://docs.docker.com/compose/install/
- **Nvidia-docker**: https://github.com/NVIDIA/nvidia-docker

### 2) Clone this repository:
```shell
git clone https://github.com/cambel/robot-learning-cl-dr
```

### 3) Build docker container:
```shell
cd ~/robot-learning-cl-dr
./BUILD-DOCKER-IMAGE.sh 
```

### 4) Run docker container:
```shell
cd ~/robot-learning-cl-dr
./RUN-DOCKER.sh 
```