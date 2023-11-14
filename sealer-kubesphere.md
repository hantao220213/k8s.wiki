# 设置本地仓库：
docker pull registry
docker run -di --name=registry -p 5000:5000 registry

vi /etc/docker/daemon.json
{
        "insecure-registries":["192.168.87.129:5000"],
        "registry-mirrors": ["https://pjblcv6c.mirror.aliyuncs.com"]
}

systemctl daemon-reload
systemctl restart docker
docker start registry


# docker打包：
docker build -f Dockerfile -t 192.168.87.129:5000/intelligent/intelligent-datastandard:1.0.0 .

docker push 192.168.87.129:5000/intelligent/intelligent-datastandard:1.0.0

docker tag intelligent-datastandard:1.0.0 192.168.87.129:5000/intelligent/intelligent-datastandard:1.0.0

kubectl run intelligent-datastandard --image=192.168.87.129:5000/intelligent/intelligent-datastandard:1.0.0

# 启动sealer:
sealer run kubernetes:v1.19.8 --masters 192.168.87.129  --nodes 192.168.87.129 --passwd 123456



