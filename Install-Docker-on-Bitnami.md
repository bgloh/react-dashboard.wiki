## Dockr Install on Bitnami LightSail
```bash
// Update the apt package index and install packages to allow apt to use a repository over HTTPS
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg2 software-properties-common

// Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

// Use the following command to set up the stable repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
    
// update
sudo apt-get update

// Install the latest version of Docker CE and containerd
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose

//At this point, Docker CE is installed and running. 
// The docker group is created but no users are added to it, 
// so you need to use sudo to run Docker commands.
// To add the bitnami user to the docker group, execute the following command

sudo usermod -aG docker bitnami


```