## Install Homebrew
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

## Install nodebrew
```sh
brew install nodebrew
```

## Install Node.js
```sh
# Check the installable version
nodebrew ls-remote

# Usage
nodebrew install-binary {version}

# Get the latest version
nodebrew install-binary latest
# Get the stable version
nodebrew install-binary stable
# If an error occurs during installation
mkdir -p ~/.nodebrew/src

# List installed versions
nodebrew ls

# Activate installed version
nodebrew use {version}

# Add environment path
echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.bash_profile
# Reflect the environment
source ~/.bash_profile

# Check installed version
node -v
npm -v
```

## Install yarn
```sh
# Add options to use nodebrew
brew install yarn --without-node

# Upgrad yarn
brew upgrade yarn

# Usage
yarn add {Package}
```

## Reference
- [Install | npm Documentation](https://docs.npmjs.com/cli/install)
- [Install | yarn Documentation](https://classic.yarnpkg.com/ja/docs/cli/install)
- [npm VS yarn](https://qiita.com/rubytomato@github/items/1696530bb9fd59aa28d8)
