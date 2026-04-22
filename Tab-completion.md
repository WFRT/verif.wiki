The ``other/verif.sh`` script contains tab completion code for the bash shell. To use it, copy it into wherever bash completion scripts are kept (e.g. ``/etc/bash_completion.d``) or call the script in your ``~/.bashrc`` file

Now hitting TAB twice after typing ``verif`` on the command-line will show the available command-line options. This will also tab complete metrics after typing ``-m``.

On linux systems, create a file called `~/.bash_completion`with the following contents:

```bash
. <full path>/verif.sh
```

where <full_path> is the full path to where the verif.sh file is located.