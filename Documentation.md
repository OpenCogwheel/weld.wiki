# Basic Project
To create a simple project in **Weld** you will need \
a ```weld.toml``` in the project directory, you can do \
this in many ways like ```$ weld new project_name```
but for the sake of this tutorial I am going to give you
a basic weld.toml file and I'll get into it soon.
```toml
[project]
name = "project_name"
type = "ConsoleApp"

[files]
cextensions = [".cpp"]

[settings]
toolset = "gcc"
src_dir = "src"
out_dir = "bin"
```
the contents you have seen above is a very simple \
example of a small **Weld** project. \
Let me explain what everything does in the file.
## The Basics
```toml
[project]
name = "project_name"
type = "ConsoleApp"
```
```[project]``` defines the what the project will be called \
which is essentially the binary name of the program and also \
the type of the project. Here is all the supported project
types:
| Type        | Linux output       |
| ----------- | ------------------ |
| ConsoleApp  | project_name       |
| SharedLib   | libproject_name.so |
| StaticLib   | libproject_name.a  |

```[files]``` basically defines what files can and cannot \
be in your project. ```cextensions``` is an array \
of all the extensions in the src_dir that **Weld** will compile \
theres also one more feature in ```[files]``` and that is \
```exclude``` which is another array like cextensions that \
allows you to put the directories of the files/folders relative \
to the src directory to not compile & link to the program, and \
if you don't fully get all of that, maybe this will help.
```toml
[files]
cextensions = [".ext"]
exclude = ["file_path", "dir_path"]
```
And lastly, we have ```[settings]```,
settings part of the ```weld.toml``` file is pretty important \
as it dictates where the the src dir and output dir is \
but not only that also the toolset which is the compiler \
**Weld** will use to compile with, as of writing this only gcc & g++ \
are currently supported, here is a snippet of ```[settings]```
```toml
[settings]
toolset = "gcc"
src_dir = "src"
out_dir = "bin"
```