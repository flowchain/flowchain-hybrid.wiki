
# Use Homebrew

```
$ brew install ffmpeg --with-fdk-aac --with-ffplay --with-freetype --with-libass --with-libquvi --with-libvorbis --with-libvpx --with-opus --with-x265

```

# List Devices

```
$ ffmpeg -f qtkit -list_devices true -i ""
$ ffmpeg -f avfoundation -list_devices true -i ""
```

# Resources

* https://trac.ffmpeg.org/wiki/CompilationGuide/MacOSX