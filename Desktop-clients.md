There are two files named `latest.json` which presumably indicate what version
of the software should be installed on the macOS and Windows platforms.
(at a guess, the app stores for iOS and Android are relied-upon to deal
with versioning, so those binaries are not directly available;
maybe somebody can find/capture an APK?)

These `latest.json` files are located at:
`https://staticcontent.cricut.com/a/software/{platform}/latest.json`

where platform is one of: `osx-native`, `win32-native`

Those JSON files contain software filenames, which can then be
downloaded from
`https://staticcontent.cricut.com/a/software/{platform}/{filename}`

For example, the latest macOS client is:
https://staticcontent.cricut.com/a/software/osx-native/Cricut%20Design%20Space%20Install%20v6.5.95.dmg

The staticcontent.cricut.com hostname is an AWS Cloudfront proxy to the underlying S3 bucket,
where the same content can be seen. For example:
https://s3-us-west-2.amazonaws.com/staticcontent.cricut.com/a/software/osx-native/latest.json

## Scripts

Use the `latest.py` script to fetch the two `latest.json` files and pretty-print
the results.

## `.dmg`

The `dmg` file is easily mounted on a recent macOS system. However, if you are working
on (say) Ubuntu, then the normal tool chain will **not** work for you, as these
`.dmg` files use the new [**LZFSE**](https://github.com/lzfse/lzfse)
compression format. This format is not recognized
by **dmg2img** nor **7z**.
[**darling-dmg**](https://github.com/darlinghq/darling-dmg)
can do it with modifications.

### darling-dmg

[**darling-dmg**](https://github.com/darlinghq/darling-dmg)
has a "standalone" build mode, or as part of a larger system. When
built in standalone mode (what we want), it does not include **LZFSE** for some
reason. One change to `CMakeLists.txt` is needed: add `-llzfse` to the link
libraries on line 99. Then, run cmake with an additional option:

`cmake -D CMAKE_CXX_FLAGS="-D COMPILE_WITH_LZFSE=1" .`

The above will generate a Makefile, which is used to a normal "make" invocation.

Mount the dmg with:

`./darling-dmg /path/to/your/file.dmg /mnt/point`

It will be mounted readonly, and you can find `app.asar` at
`${appname}.app/Contents/Resources/app.asar`

### 7zip

According to https://www.7-zip.org/history.txt, it looks like version 18.01
supports the new LZFSE format. Ubuntu 18.04 and 20.04 install version 16.02.

TODO: test a recipe to reach `app.asar` via an upgraded 7zip

## Unpacking the `.asar`

Once you have mounted the `.dmg` (per above), then you can unpack the
Electron app (in `app.asar`) using the `unpack.py` script. Give it the mount
point of the `.dmg` and it will locate the application, and then the
`app.asar` file.
For example:

`$ ./unpack.py /mnt/point app.6.6.121`

The contents of `app.asar` will then be extracted into the given directory.

If you have an extracted app, and are unclear about its version, then it is
easily discoverable: `head -1 package.json`

