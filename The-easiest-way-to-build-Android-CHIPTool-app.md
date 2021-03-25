1. Move to the root of `connectedhomeip` project.
1. Run a Docker container with CHIP source dir mounted in `/home/connectedhomeip`. If the image is not available locally, Docker will fetch one for you.

    ```bash
    $ docker run --interactive --tty --rm --volume "$PWD:/home/connectedhomeip" --workdir "/home/connectedhomeip" connectedhomeip/chip-build-android bash
    ```

1. Accept all Android SDK licenses.

    ```bash
    $ yes | "$ANDROID_HOME"/tools/bin/sdkmanager --licenses
    ```

1. Bootstrap the environment.

    ```bash
    $ ./scripts/build/gn_bootstrap.sh
    ```

1. Build CHIP libs. You can choose from `arm`, `arm64`, `x86` or `x64` target CPU arch.

    ```bash
    $ TARGET_CPU="arm64" ./scripts/examples/android_app.sh
    ```

1. Build CHIPTool app.

    ```bash
    $ pushd src/android/CHIPTool/; ./gradlew build; popd
    ```

The apk files (debug and release) are available in **src/android/CHIPTool/app/build/outputs/apk/**.