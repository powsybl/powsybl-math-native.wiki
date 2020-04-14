To release powsybl-math-native, you have to download the three DLL produce by the github actions workflow, package them as a JAR file and publish it on sonatype.

# Requirements
The `download-artifact.py` script requires `python 3` and additional modules:
- requests: Requests HTTP library

You also need to create a [[personal access token|Personal-GitHub-Token]] to be allowed to download the artifacts through the Rest API.

# Release
To release the project, follow these different steps.

## Clone the repository and checkout the correct tag
```
$> git clone https://github.com/powsybl/powsybl-math-native
$> cd powsybl-math-native
$> git checkout tags/vX.Y.Z
```

## Download the artifacts
```
$> ./download-artifact.py
GitHub token: ********************
GitHub workflow ID: 78055242
Workflow 78055242: 3 artifacts found...
Downloading libmath.dylib...
Downloading libmath.so...
Downloading math.dll...
```

The files are automatically downloaded and saved in the `target` folder, with the good tree structure:
```
$> tree target/classes
target/classes/
└── natives
    ├── linux_64
    │   └── libmath.so
    ├── osx_64
    │   └── libmath.dylib
    └── windows_64
        └── math.dll

4 directories, 3 files
```

## Create the jar file and deploy to maven central
To package the DLL as a jar file and deploy it to maven central, we use a simple maven project.  
**NB:** Do *NOT* forget to enable the _release_ profile
```
$> mvn deploy -Prelease
```
Once the jar has been uploaded, log in the sonatype web portal to close the stagging repository and release it.
