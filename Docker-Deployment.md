RootTheBox comes included with an easy to use docker-compose configuration intended for development use.

### Preliminary
This assumes you have Git, [Docker](https://docs.docker.com/) and [docker-compose](https://docs.docker.com/compose/) installed.

#### Clone RootTheBox
1. Clone the Github repo, ```git clone git://github.com/moloch--/RootTheBox.git```
1. Switch into the repo directory, ```cd RootTheBox```

### Run RootTheBox
_Note: If running Windows, you may need to share your drive for the Linux container under [docker application settings](https://docs.docker.com/docker-for-windows/#shared-drives)._
```
docker-compose up
```
Site: `http://localhost:8888`

Login: `admin` Password: `rootthebox`

### Debug
Adding `"--debug"` as an `ENTRYPOINT` argument in the `Dockerfile` will enable debugging / stack trace in the console.