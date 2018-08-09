* You need to import all the github dependencies using _go get_
* Make a file called _token.go_ in the base dir and add the following lines:

`package main`

`var Token = "INSERT_BOT_TOKEN_HERE"`
* Run bot using _go run main.go env.go token.go_ or build by typing _go build_