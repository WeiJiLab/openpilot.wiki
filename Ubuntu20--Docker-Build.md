未完成,目前编译环境可参考https://github.com/WeiJiLab/openpilot-rootfs/blob/main/README.md

sudo apt update  
sudo apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common  
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  
sudo add-apt-repository "deb [arch=arm64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"  
sudo apt update  
sudo apt install docker-ce docker-ce-cli containerd.io  
