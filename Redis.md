Redis is needed for sending messages to clients. Install and launch it before starting Rotor:

### Windows
Download and install latest [msi installer](https://github.com/MicrosoftArchive/redis/releases).
Run executable.

### OSX
```bash
// install
brew install redis
 
// run
redis-server

// for testing with physical devices
redis-server --protected-mode no
 
// logs
redis-cli monitor
 
// test channels (sub/pub)
redis-cli PUBLISH d7bec76dac4e holi // redis-cli PUBLISH <Flamebase.id> message
```
### Ubuntu
```bash 
// install
sudo apt-get install redis-server
 
// run
sudo service redis-server status
```
