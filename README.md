# gensyn-swarm-node

run gensyn swarm node

## purchase vps

- go to: https://xorek.cloud/?from=31744
- create account
- top up minimum $1.2 via crypto payment
- got to vps
- purchase fourth one ( DE-R9-16 )
- seletc ubuntu 24.04
- disable autopayment & agree terms & condirions
- purchase node

open terminal on you pc

login your vps: ssh root@your vps ip
enter your vps password

## for only swarm role

- go to: https://marketplace.octa.space/
- create account & topup some $octa ( withdraw from mexc )
- select gensyn ai public testnet
- select rtx 4090, 24gb ram ( county canada )

```
cd $HOME && \
sudo apt update && sudo apt upgrade -y && \
sudo apt install screen curl iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev python3 python3-pip python3-venv python3-dev -y && \
sudo apt update && \
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash - && \
sudo apt install -y nodejs && \
node -v && \
npm install -g yarn && \
yarn -v && \
sudo rm -rf /usr/local/go && \
curl -L https://go.dev/dl/go1.22.4.linux-amd64.tar.gz | sudo tar -xzf - -C /usr/local && \
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> $HOME/.bash_profile && \
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> $HOME/.bash_profile && \
source $HOME/.bash_profile && \
go version && \
go install github.com/Deep-Commit/gswarm/cmd/gswarm@latest && \
gswarm --version && \
gswarm
```
remaining steps, check my twitter thread: 

follow me on x: https://x.com/CryptoNaveeen
