## 安裝 Docker CE

```
curl -sSL https://get.docker.com/ | sh
sudo usermod -aG docker pi
sudo systemctl restart docker
sudo systemctl enable docker
docker run hypriot/armhf-hello-world
```