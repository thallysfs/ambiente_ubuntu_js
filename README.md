# Ambiente Dev no Ubuntu
### Comandos para configurar um ambiente de desenvolvimento

#### Executar comandos a seguir para atualizar os pacotes

    sudo apt update -y
    sudo apt upgrade -y

#### Git

```
sudo apt install git
```
##### Configurar Nome de Usuário e E-mail
```
git config --global user.name "Seu Nome"
git config --global user.email "seu_email@exemplo.com"
```

#### cUrl

    sudo apt install curl

#### Instalando o Node.JS e o Node Version Manager (NVM)
```
 sudo apt install build-essential libssl-dev
```
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```
###### Instalando o Node.js
```
nvm ls-remote
```
```
nvm install v14.11.0
```
```
node -v
```
  
#### Instalar e configurar ZSH

    sudo apt install zsh -y
    chsh -s /bin/zsh
    zsh

#### Instalar Oh-my-zsh! -> https://ohmyz.sh/

    sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

#### Instalar Zsh Autosuggestions

https://github.com/zsh-users/zsh-autosuggestions

    git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

#### Instalar Zsh Syntax Highlighting
https://github.com/zsh-users/zsh-syntax-highlighting

    git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

#### Instalar o Zsh Completions

    git clone https://github.com/zsh-users/zsh-completions.git

#### Mudar plugins
plugins=(git zsh-autosuggestions zsh-syntax-highlighting zsh-completions)

#### Ajustar zshrc
Abra o arquivo: **nano ~/.zshrc**
Vá até a última linha e cole:
```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # Carrega o nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # Carrega o nvm bash_completion
```
Obs.: Após salvar, feche o terminal e abra novamente

#### Instalar Docker

Set up Docker's `apt` repository.
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

Install the Docker packages.

    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Verifique se o Docker está funcionando:

    sudo systemctl status docker
Se precisar iniciar manualmente, execute:

    sudo systemctl start docker
Teste instalação

    sudo docker run hello-world
