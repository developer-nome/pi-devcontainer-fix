In order to use Apple's container system instead of Docker Desktop and have the devcontainer use oMLX, you need to install and run these tools, some in separate terminal windows:  

---
container system start 

socktainer  

docker context use socktainer  

socat TCP-LISTEN:8000,bind=192.168.64.1,fork,reuseaddr TCP:127.0.0.1:8000
