**recond** is the daemon program that runs on the machines.

**recond** stores the config files in the user's home directory as a `.recond` file. This is a naive way of doing things and is probably wrong. It is recommended that the config files of daemon programs are stored in the /etc/ folder. In the future, the config file location can be changed.