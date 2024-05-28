## 💻 How To Run <a id="install"></a>

### 🐧 Ubuntu Requirements

#### 1º Installing NVM, NodeJS and NPM
First you need to [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) runtime, in this case, using [NodeJS](https://nodejs.org/en), in terminal run:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
To download Node Version Manager (NVM), and to install Node:
```bash
nvm install 20
```
You can verify if the installation was correct with:
```bash
node -v
```
To see the NodeJS version installed, and the version of Node Package Manager ([NPM](https://www.npmjs.com/))
```bash
npm -v
```
#### 2º Insalling Yarn
But instead of using NPM to conrol the packages, we using [Yarn](https://yarnpkg.com/) globally, running this code:
```bash
npm install --global yarn
```
Verifing the installation:
```bash
yarn -v
```

#### 3º Installing Git, Clone App and Install Dependencies

Now you can clone the repository using [Git](https://git-scm.com/):
```bash
sudo add-apt-repository ppa:git-core/ppa
```
To add the PPA, and to really install Git:
```bash
sudo apt update; apt install git
```
Finally you can download project with:
```bash
git clone git@github.com:a-resenha/resenhazord2.git
```
Enter the directory of the bot:
```bash
cd resenhazord2/
```
Execute this command to install all dependencies of bot:
```bash
yarn install
```