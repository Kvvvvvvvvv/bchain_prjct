# ChainMed - Blockchain-Based Medical Platform

This is a decentralized medical platform built on Ethereum blockchain technology.

## Features

- Secure patient data management
- Decentralized donor-recipient matching system
- Transparent and tamper-proof medical records
- Smart contract-based verification system

## Technologies Used

- Solidity (Smart Contracts)
- JavaScript (Frontend)
- Web3.js (Blockchain Integration)
- Truffle (Development Framework)
- Ganache (Local Blockchain)

## Prerequisites

You need to have these software installed on your machine to run the project:

### Node.js

#### Windows:
1. Visit the NodeJS web page at https://nodejs.org/en/
2. Download and install the LTS version.
3. Download the installer and run it. This will install both NodeJS and NPM (Node Package Manager).

Note: If you're on Windows 11, make sure to have latest LTS version of nodejs installed, or else you'll probably run into some issues.

#### Arch Linux:
Open a terminal and type the following command.
```sh
sudo pacman -S nodejs npm
```

#### Ubuntu:
Open a terminal and type these commands in order.
```sh
sudo apt update
sudo apt install nodejs
sudo apt install npm
```

#### RedHat, Fedora, CentOS:
```sh
sudo yum update
curl -sL https://rpm.nodesource.com/setup_14.x | sudo bash -
```

#### MacOS:
1. Download the LTS application binary for MacOS.
2. When the file finishes downloading, locate it in Finder and double-click on it.
3. Go through the entire installation process.

### Truffle
Open the command prompt or terminal and execute the following command.
```sh
npm install -g truffle
```

### Ganache
Visit the Ganache webpage at http://trufflesuite.com/ganache/
Download the platform binary for your OS and install it.

### Git

#### Arch Linux
```sh
sudo pacman -S git
```

#### Ubuntu
```sh
sudo apt update
sudo apt install git
```

#### Windows
Install gitbash from https://gitforwindows.org/

## Installation

### Download
1. Open gitbash or terminal.
2. Clone the repo.
3. Traverse into the app folder.
   ```sh
   cd ChainMed/app
   ```
4. Install npm dependencies.
   ```sh
   npm install
   ```

### Connect Ganache
While the npm dependencies are being installed, follow these instructions.
1. Open ganache.
2. Click on "New Workspace".
3. Select "Add Project" and add the truffle-config.js file located in the ChainMed folder.
4. Confirm by pressing "Save Workspace" on the top-right corner.
5. Navigate to the "Contracts" tab and you should notice DonorContract is not deployed.

### Deploy Contract
Back in the gitbash or terminal window instance in which you were downloading npm dependencies, wait for it to finish up and then type in the following commands to deploy the contract.
```sh
truffle compile && truffle migrate
```

### Run the server
Now that everything is set-up, you can run the server.
1. Run the following command
   ```sh
   npm run dev
   ```
2. Open a browser and go to http://localhost:8080/

## Project Structure

- `contracts/` - Solidity smart contracts
- `migrations/` - Deployment scripts
- `test/` - Test files
- `app/` - Frontend application
  - `src/` - Source files
  - `src/html/` - HTML pages
  - `src/css/` - Stylesheets
  - `src/images/` - Images

## License

This project is licensed under the MIT License.