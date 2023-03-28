```
sudo apt install curl
```
```
sudo apt install docker.io
```
```
sudo apt install python3 python3-pip
```
```
python3 -m pip install --user docker-compose
```
```
sudo usermod -aG docker $USER && su $USER
```
```
docker-compose -f greenbone-community-edition/docker-compose.yml -p greenbone-community-edition pull
```
```
docker-compose -f greenbone-community-edition/docker-compose.yml -p greenbone-community-edition up -d
```
```docker-compose -f greenbone-community-edition/docker-compose.yml -p greenbone-community-edition logs -f
```