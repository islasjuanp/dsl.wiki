# Como ejecutar en docker

## Instalar docker
Docker es una aplicación que hace que sea sencillo y fácil de ejecutar 0
procesos de aplicación en un contenedor, que son como máquinas virtuales, 
sólo más portátil, más amigable con los recursos y más dependiente del sistema
operativo del host.

[www.docker.com](https://www.docker.com/)

Dockerfile
```
FROM elixir:1.5.0
MAINTAINER Juan Pablo Islas @islasjuanp

COPY . /tmp
WORKDIR /tmp

CMD ["iex", "-S", "mix"]

```

## Generar imagen

```bash
docker build -t elixir-dsl .
```

## Ejecutar container

```bash
docker build -t elixir-dsl .
```


[Inicio](Home)
