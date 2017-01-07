To add tab completion abilities to the verif command, follow this proceedure:

1) Install verif as usual

2) Run the command ``python other/create_bash_completion.py > verif.sh``

3) Move ``verif.sh`` into wherever bash completion scripts are kept (e.g. ``/etc/bash_completion.d`` or call the script in your ``~/.bashrc`` file

Now hitting TAB twice after typing ``verif`` on the command-line will show the available command-line options. This will also tab complete metrics after typing ``-m``.