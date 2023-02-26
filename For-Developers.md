# For Developers

This Wiki Page was designed for developers whom are interested in contributing to PolygonDB.
Due to the fact that I am busy with other projects, I won't have too much time to work PolygonDB. 
However, if you are interested in performing a pull request then this wiki page will help clear up some things you need to know. 

## Go Packages
PolygonDB uses three main external packages:
```
	github.com/JewishLewish/PolygonDB/GoPackage/gabs.Revisioned v0.0.0-20230226215649-54e6026e344d
	github.com/bytedance/sonic v1.7.0
	nhooyr.io/websocket v1.8.7
```

### gabs.Revisioned
Gabs "Revisioned" is a package made for PolygonDB that is based off of gabs.Containers. The only difference being is that Gabs Revisioned uses bytedance/sonic to perform faster json parsing. 
Gabs is used for making []interface{} a lot easier to work with. 

### bytedance/sonic
Bytedance Sonic is a Go Package for Json Parsing. It is considered the **best** json encoding/decoding for Go Lang. 

### nhooyr.io/websocket
Nhooyr websocket is a websocket system designed to be faster and more memory efficient compared to Golang's net/http package.
Formally, PolygonDB did used to have Gorilla/Websockets **however** it contained a problem with memory leaking / poor memory management. 


## Notes for Contributing to PolygonDB
Make sure the following applies to your contribution:
* It operates similarly (or in little change) to the current state of PolygonDB 
* It can work with both Mercury / Rockferry version 
* It offers better performance / memory efficiency compared to the current state of PolygonDB 



