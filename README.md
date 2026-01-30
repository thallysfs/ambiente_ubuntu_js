# Ambiente Ubuntu js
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
