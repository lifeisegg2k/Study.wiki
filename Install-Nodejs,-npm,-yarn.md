## Install 
```sh
sudo apt update
sudo apt install nodejs npm yarn
```

## Version Up
### Node.js
```sh
sudo npm cache clean 
sudo npm install -g n
sudo n stable
hash -r
```
### npm 
```sh
sudo npm update -g npm
```

### Install package with npm
```sh
# global
sudo npm install --global {Package}
sudo npm i -g {Package}

# local - Development
npm install --save-dev {Package}
npm i -D {Package}

# local - Deploy
npm install --save {Package}
npm i -S {Package}
npm install --save-prod {Package}
npm i -P {Package}
```

### Install package with yarn
```sh
# Init package.json
yarn init
# Install all dependencies defined in package.json file
yarn install
# Add Package
yarn add {Package | Package@Version | Package@tag}
```

## Reference
- [Install | npm Documentation](https://docs.npmjs.com/cli/install)
- [Install | yarn Documentation](https://classic.yarnpkg.com/ja/docs/cli/install)
- [npm VS yarn](https://qiita.com/rubytomato@github/items/1696530bb9fd59aa28d8)
