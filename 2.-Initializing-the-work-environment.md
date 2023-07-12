## Prerequisites
As a prerequisite, you must already have JDK (v17+), bGames [microservices and the database](https://github.com/Gsimken/BGames-Minecraft-Library/wiki/Guide-for-bGames-Library-Developers) running and a Forge or Fabric project ready to start.

If you need additional information on how to start a project in one of the modloaders, you can consult the following pages:
- [Minecraft Forge](https://docs.minecraftforge.net/en/latest/gettingstarted/#from-zero-to-modding)
- [Fabric](https://fabricmc.net/wiki/tutorial:setup)

## Getting Started
The first thing is to add the bGames library to your mod. For this you have 2 ways to do it, both in Gradle: the first one, integrating it using [Curse Maven](https://www.cursemaven.com) and the second one using flatDir.

### Integration with Curse Maven
Add Curse Maven to your repositories in `build.gradle`
```gradle
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```
Now, depending on whether you are using FabricMC or Minecraft Forge, the way to add the dependency will vary. Continue based on the modLoader you are working with

- #### Forge
```gradle
dependencies {
    implementation fg.deobf("curse.maven:<project_name>-<project_id>:<file_id>")
}
```
- #### Fabric
In addition to adding the library, it is necessary to add fabric-api.
```gradle
dependencies {
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"
    modImplementation "curse.maven:<project_name>-<project_id>:<file_id>"
}
```
In `project_name` goes an identifier of your choice, a good idea could be `bgames-library`.

In `id_project` should be the [bGames Library](https://www.curseforge.com/minecraft/mc-mods/bgames-library) identifier, this is located on the right side of the CurseForge page, and `id_file` is the unique identifier at the end of the link when you are checking out a file. For more detailed information, see [Curse Maven](https://www.cursemaven.com)..

Currently, CurseForge offers a feature when entering a mod, which allows you to generate this line automatically for copying and pasting.

For example, in the Forge file of the library it would look like this.
![CurseForge forge mod line Image](https://drive.google.com/uc?export=view&id=1nHtwT3h08FH93QsQZm7KFAHlyoTzgZO6)
And in the case of Fabric like this.
![CurseForge fabric mod line Image](https://drive.google.com/uc?export=view&id=1m_1nTzLnlzIPiGBYNrGDyWA4MKENp706)

At this point, you can proceed to the next section.

### Using flatDir
To use flatDir, it is necessary to download the library beforehand. In this case, we will use the `.jar` with the following characteristics:

- Name: bgameslibrary-<modloader>-1.0.4-1.19.2.jar
- Group: net.gsimken
- Mod Id: bgameslibrary
- Version: 1.0.4-1.19.2

The first step is to place the downloaded file in a folder at the root of the project. For the example, the name `libs` will be used. This name should be added in the following way to your repositories in `build.gradle`
```gradle
repositories {
     flatDir {
         dir 'libs'
    }
}
```
With this added, it is time to add the library to the dependencies. It will depend on the modloader used which line to use.
- #### Forge
```gradle
dependencies {
       implementation fg.deobf("net.gsimken.bgameslibrary:bgameslibrary-forge:1.0.4-1.19.2")
    }
```
- #### Fabric
In order to add the library, it is necessary to add fabric-api.
```gradle
dependencies {
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"
	modImplementation "net.gsimken.bgameslibrary:bgameslibrary-fabric:1.0.4-1.19.2"
}
```
For more details on dependencies in flatDir,please refer to the [Modding Tutorial](https://moddingtutorials.org/dependencies/#your-computer)

At this point, it is possible to move on to the next section.

### bGames Library as a dependency
Since you will be using functionalities from the project, it is necessary to add it as a dependency to the projects you are creating, that is, as a mandatory requirement for the user who uses the new mod. To do this, it is necessary to add it in the mod specifications, so the game can alert users when they do not have bGames Library in their mods folder.

To add the dependency in Forge, it is necessary to add to the `mods.toml` file an extra item at the end of the file.
```toml
[[dependencies.examplemodid]]
    # the modid of the dependency
    modId="bgameslibrary" #mandatory
    # Does this dependency have to exist - if not, ordering below must be specified
    mandatory=true #mandatory
    # The version range of the dependency
    versionRange="[1.0.4,)" #mandatory
    # An ordering relationship for the dependency - BEFORE or AFTER required if the relationship is not mandatory
    ordering="BEFORE"
    # Side this dependency is applied on - BOTH, CLIENT or SERVER
    side="BOTH"
```
The above code specifies that the product developed with mod id "examplemodid" requires a dependency whose mod id is "bgameslibrary", accepting any version from 1.0.4 onwards. Additionally, this dependency must be loaded before the "examplemod", and must be both on the server and on the client.

For Fabric, the dependency is added to the `fabric.mod.json` file, in a similar way to the previous one. If you do not have a "depends" item, it is necessary to add it like this.
```json
"depends": {
    "fabricloader": ">=0.7.4",
    "minecraft": ">=1.19.2",
    "bgameslibrary": ">=1.0.4"
},
```

If you have made it this far, congratulations! Your working environment is now ready. You can now go on to review the features offered by bGames Library.
