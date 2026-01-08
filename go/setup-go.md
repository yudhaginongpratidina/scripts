# SETUP GOLANG

Download :

```bash
wget https://go.dev/dl/go1.24.11.linux-amd64.tar.gz
```

Delete Config (Old Version)

```bash
sudo rm -rf /usr/local/go
```

Extract to `/usr/local`

```bash
sudo tar -C /usr/local -xzf go1.24.11.linux-amd64.tar.gz
```

Add to Path

```bash
nano ~/.bashrc
```

```env
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
```

Update

```bash
source ~/.bashrc
```

```bash
go version
```