# Description
If you run a CHIP project with Visual Studio Code [VS development](https://github.com/ARMmbed/connectedhomeip/blob/master/docs/VSCODE_DEVELOPMENT.md) you may have run into an issue with creating symlinks. The problem is a bit complex because you checkout the CHIP project on Windows OS but run Docker image under Linux system. As a result, the CHIP project's symbolic links may be created incorrectly. You can see that symbolic links are checked out as small plain files that contain the link text. 

# Solution
The simplest solution for this issue could be to convert these plain files to Linux symbolic link.
You can use bash script for that:

    #!/usr/bin/env bash

    dir=$1
    if [ ! -d "${dir}" ]; then
    echo "Wrong input directory"
    exit 1
    fi

    FILE_LIST=$(git ls-files -s $dir | awk '/120000/{print }')
    root=$PWD

    for file in $FILE_LIST; do
        read -r link_path <$file
        ln -sf "$root/${file%/*}/$link_path" "$root/$file"
    done

Create a conversion script in the root CHIP project directory. Then run by passing in the argument the directory in which the conversion should be performed. 

Example:
_bash ScriptName.sh examples/shell/nrfconnect/_

# Result
All plain files with the link text from the indicated directory should be replaced with symbolic links.