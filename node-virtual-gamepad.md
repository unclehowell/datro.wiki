# Install Node.js

```
curl -sL https://deb.nodesource.com/setup_9.x | sudo bash -
sudo apt install -y build-essential python-dev nodejs npm
Update Node.js and NPM
```

You may also need development tools to build native addons:
```
sudo apt-get install gcc g++ make
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```

Then run:

```
sudo npm cache clean -f
sudo npm install -g n
sudo n 9
sudo npm install -g npm
```

Install Virtual Gamepad (Must Be Run As Root!)

```
sudo -i
cd /
git clone https://github.com/miroof/node-virtual-gamepads
cd node-virtual-gamepads
npm install
```

sudo npm install pm2 -g
sudo pm2 start main.js
sudo pm2 startup
sudo pm2 save
