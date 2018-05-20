Pathplanner comes bundled with a command-line parser to parse arguments that get passed to it. The main use for this is to be able to export trajectories from a project file via the command line. Mercury 1089 uses this to integrate the generation of trajectories with the deploy task for the robot code. [See the implementation here](https://github.com/Mercury1089/template-robot-code/blob/b19b43d4eb6e4868189bf9054eb2d3faecbceecb/robot/build.gradle#L120).

## Usage
```
java -jar pathplanner.jar [OPTIONS...]
```

## Options
- `-f, --import-files <file1,file2,...>`: Define project files to generate trajectories for
- `-h, --help`: Display help dialog
- `-i, --import-dir <dir>`: Define directory containing all project files to generate trajectories for
- `-n, --no-gui`: Run Pathplanner in no-gui mode (default when you use the `-h` flag)
- `-o, --output-dir <dir>`: Define export directory for all trajectories
- `-x, --file-extension <dir>`: Define filetype for the exported trajectories; possible arguments: `csv, traj`.