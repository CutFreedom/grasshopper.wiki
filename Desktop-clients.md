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
