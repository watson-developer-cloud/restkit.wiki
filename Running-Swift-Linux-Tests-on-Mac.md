## Setup

Install Docker. See the install instructions in the [Docker documentation](https://docs.docker.com/docker-for-mac/install/).  

## Run

From the root of the project:
``` 
docker run -i -t -v $(pwd):/root/restkit swiftdocker/swift:4.1 /bin/bash
cd ~/restkit
swift build
swift test
```