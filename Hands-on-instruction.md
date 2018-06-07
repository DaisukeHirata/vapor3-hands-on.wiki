# Vapor3 hands-on

## Installing Vapor Toolbox

open *terminal*, and execute the following command:

```shell=
eval "$(curl -sL check.vapor.sh)"
```

![](https://i.imgur.com/GeT7ur8.png)

> Vapor 3 requires Swift 4.1, both in Xcode and from the command line.
 
### Installing on macOS

Vapor uses Homebrew to install the Toolbox.

In Terminal run the following command: 

```shell=
brew install vapor/tap/vapor
```

### Installing on Linux

primarily on using Xcode and macOS for developing your applications. However, everything you build with Vapor will work on versions of Linux that Swift supports. At the time of this hands-on, these are Ubuntu 14.04, Ubuntu 16.04 and Ubuntu 16.10. The Vapor Toolbox will work in exactly the same way, with the exception that you can’t use Xcode projects on Linux.

```shell=
sudo apt-get install vapor -y
```

## Hello Vapor 

clone or fork this repo
https://github.com/DaisukeHirata/vapor3-hands-on.git

```shell=
cd vapor3-hands-on
git checkout -b hello-vapor 73eb5f1ab336ad5fa8253321bbf0018e729ecf77
vapor build
vapor run
```
visit http://localhost:8080/hello

### Generate an Xcode project and open it

```shell=
vapor xcode -y
```

![](https://i.imgur.com/gQFdkPR.png)

### Creating your own routes

https://github.com/DaisukeHirata/vapor3-hands-on/commit/a9125011800c5d594e927a8448080d9491ff23dc

visit http://localhost:8080/hello/vapor

### Get request path

https://github.com/DaisukeHirata/vapor3-hands-on/commit/003f506dd8f61565334e20f0382de29b3f3b65ee

visit http://localhost:8080/hello/goodbye

### Accepting data by POST

https://github.com/DaisukeHirata/vapor3-hands-on/commit/f8310c06e213afdc3a9a5b61bbd2d450b55c5bd7

*postman*

![](https://i.imgur.com/pKu4LWv.png)

![](https://i.imgur.com/QWerJ5o.png)

```json=
{
    "name": "Tim"
}
```

press *Send*

### Returning JSON

https://github.com/DaisukeHirata/vapor3-hands-on/commit/ac2f1dd29b576fa09a15d2c528cf49b985804f74

## Fluent and Persisting Models

### Adding Fluent Model and SQLite

Fluent is Vapor’s ORM or object relational mapping tool.

Since Xcode projects are discardable when using Vapor — they’re entirely optional — it’s best practice to create your project files outside of Xcode. This lets the Swift Package Manager, which is used by the Vapor Toolbox, ensure that they link to the correct targets. Create a file to hold the Acronym model:

```shell=
touch Sources/App/Models/Acronym.swift
```

This command will create a Swift file inside the App module’s Models directory called Acronym.swift. Now generate your Xcode project:


```shell=
vapor xcode -y
```

![](https://i.imgur.com/CghyVZ5.png)


https://github.com/DaisukeHirata/vapor3-hands-on/commit/83ccfc4a8781f502f7b5fbe28ea6f25cefa685ca


## Configuring A Database

- sqlite
- PostgreSQL
- MySQL

### postgres in Docker

```shell=
docker run --name postgres -e POSTGRES_DB=vapor -e POSTGRES_USER=vapor -e POSTGRES_PASSWORD=password -p 5432:5432 -d postgres
docker ps
```

```shell=
docker stop postgres
docker start postgres
```

```shell=
docker rm postgres
```

### change database from sqlite to postgres

https://github.com/DaisukeHirata/vapor3-hands-on/commit/9030f081d62bfb0eaabf7be1895e1f508e06860e

In Terminal, type the following, to regenerate your Xcode project (close the project first if you have it open) to bring in the new dependencies:

```shell=
vapor xcode -y
```

### use Enviroment variable for database connection

https://github.com/DaisukeHirata/vapor3-hands-on/commit/830fdec07a96b62d243d09da0e2aa89c1457f4bb

## CRUD Database Operations

### get all acronyms

![](https://i.imgur.com/dwAF8ql.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/83e74f4ef919f9e89a98cb32c19fd611c0435e49

### get a single acronym

![](https://i.imgur.com/0CLdy7M.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/e13e5c4fac5fcb2b3536b5976f7664395deb7c0d

### update acronym

![](https://i.imgur.com/gN9bhX5.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/53180a49a59bdd8ca0a657682e40db0aa459f3e9

### delete acronym

![](https://i.imgur.com/Ed202Rz.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/a06676cfa5e28d8991b5704aa0891ac9c4afb4da

### search acronyms with short term

![](https://i.imgur.com/bXgTG08.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/cd5195a0ec76626289114e3cf88c72192c8a78b4

### search acronyms with long term

![](https://i.imgur.com/A3RSNW9.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/862b50bcd79b89c6465923a73767f2f7574110a5

### get first acronym

![](https://i.imgur.com/nsBKSDO.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/bd5bcc92c9e3b6740be630c7ac98dc953c8f324b

### get acronym list sorted

![](https://i.imgur.com/YbjIh5m.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/8c76bf52d520d57b6b5a5ec19202e1ccf688fc88

## Controllers

### move logic to AcronymsController

```shell=
# 1 
mkdir Sources/App/Controllers
# 2
touch Sources/App/Controllers/AcronymsController.swift
# 3
vapor xcode -y
```

![](https://i.imgur.com/GwPYjHw.png)

https://github.com/DaisukeHirata/vapor3-hands-on/commit/c5241699faac9f978dc2dbf7db68bf980374f071


### move other logics to AcronymsController

https://github.com/DaisukeHirata/vapor3-hands-on/commit/585ccb97dd9521e20ca5e4d26a7b9079f27efb80

## Parent Child Rela7onships 


## Sibling Relationships


## Testing 
## Creating a Simple iPhone App
## Creating a Simple iPhone App
## Templating With Leaf
## Beautifying Pages
## Making a Simple Web App, Part1 
## Making a Simple Web App, Part2