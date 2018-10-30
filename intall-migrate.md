For what it's worth, here's my .bash_profile, that works well for me on a mac with Atom, after installing go with Homebrew:

````
export GOROOT=`go env GOROOT`
export GOPATH=/Users/yy/Projects/go
export GOBIN=$GOPATH/bin
export PATH=$PATH:$GOBIN
````

`cd old.thing/migrate && go install`
