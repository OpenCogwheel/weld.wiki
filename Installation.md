> [!Warning]
> ***Weld*** **currently only supports linux!** \
> **Other operating system will be coming in a later version.**

# From source
Installing from source is the current recommended way to install \
**Weld** as its currently the only way to properly install it.

First, download the repo:
```
$ git clone https://github.com/OpenCogwheel/weld
```
Next you will need to install it, since most likely you don't have an \
existing weld install you'll have you compile it from cmake:
```
$ cmake -G Ninja -B bin
$ cmake --build bin
```
currently ninja is the recommended generator. \
Next to properly install it, weld has a builtin feature for this:
```
$ ./bin/weld install
```
On linux and linux only this should install it in /usr/bin but you can \
change this in the ```weld.toml``` file.