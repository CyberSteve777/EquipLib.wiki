Welcome to the EquipLib wiki! Here you'll learn how to create equipment that gives effects based on different circumstances.

To start making these, you need to include the library into your development environment. To do so, use this gradle snippet:

```gradle
repositories {
    maven {
        name = "Cloudsmith"
        url = "https://dl.cloudsmith.io/public/cyberworkspace/equiplib/maven"
    }
}

dependencies {
    compileOnly "me.cybersteve:equiplib-common:${equipLibVer}" // multi-loader common side
    implementation "me.cybersteve:equiplib-neoforge:${equipLibVer}" // neoforge
    modImplementation "me.cybersteve:equiplib-fabric:${equipLibVer}" // fabric
}
```

for version `equipLibVer` check modrinth or curseforge page, the format is `<lib version>+mc<minecraft version>`

The wiki is currently for minecraft version: `1.21(.1)`