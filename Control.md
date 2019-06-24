## komodo.control

### getinfo():
    The getinfo method returns an object containing various state info.

    :return: JSON string conataining wallet state and network state info

### help(command=''):
    The help method lists all commands, or all information
    for a specified command.

    :param command: (string, optional) the command requiring assistance
    :return: "help" (JSON string) the command requiring assistance

### stop():
    The stop method instructs the coin daemon to shut down.

    :return: JSON string: Komodo server stopping
