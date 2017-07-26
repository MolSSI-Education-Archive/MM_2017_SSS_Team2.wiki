Basic syntax:

`rsync options source destination`

Common options:

-v : verbose
-a : archive mode, archive mode allows copying files recursively and it also preserves symbolic links, file permissions, user & group ownerships and timestamps
-z : compress file data
-h : human-readable, output numbers in a human-readable format
--delete: delete extraneous files from destination dirs
Examples:

Copy/Sync a Directory from Local Machine to a Remote Server:

`rsync -avzh --delete dir/ user@hostname:~/`

Note: This command will delete files on remote server if they are not on the local machine because of the --delete option.

Copy a Remote Directory to a Local Machine

`rsync -avzh user@hostname:~/dir .`

References:

http://www.tecmint.com/rsync-local-remote-file-synchronization-commands/