## Environment setup
Installs or upgrades Golang to at least 1.13  
`sudo apt-get update`  
`sudo apt-get install golang-go`  
Check 'go version'

Installs C library zeromq / libzmq   
`sudo apt-get install libzmq3-dev`


Setup $GOPATH
For older testnet code using Golang 1.11 without Go Modules, all codebase needs to be inside $GOPATH.
Now $GOPATH is not required, this is only for simplicity.

Edit ~/.bashrc  
For AWSCloud9 VM, paths need to inside $HOME/environment so IDE and code formatter works:
```
export GOPATH=$HOME/environment/go
export PATH=$PATH:$GOPATH/bin
alias cdk="cd $GOPATH/src/github.com/kardiachain/go-kardiamain"
```
For normal machine:
```
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
alias cdk="cd $GOPATH/src/github.com/kardiachain/go-kardiamain"
```
Reload terminal or run `source $HOME/.bashrc` to set new env vars.

Create directories   
`mkdir -p $GOPATH/src`  
`mkdir -p $GOPATH/bin`  

## Downloads & runs go-kardia cmd process
```
git clone https://github.com/kardiachain/go-kardiamain $GOPATH/src/github.com/kardiachain/go-kardiamain
cdk
cd ./cmd
go install
```