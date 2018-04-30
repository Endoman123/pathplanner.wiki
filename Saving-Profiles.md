![alt text][logo1]

[logo1]: https://github.com/Endoman123/motion-profile-generator/blob/master/images/exportprofile.jpg

1. Enter the root name for the trajectory as the file name
2. Choose the type of export you want to save the trajectories as
   - *.csv: Comma Separated Values, human readable
   - *.traj: Binary Trajectory file, not human readable

3-5 trajectories should be exported, depending on the type of drive base you use:
- Source trajectory: the center trajectory, what is created regardless of the drive base.
- **Tank Drive:**
  - Left Trajectory: trajectory for the left side of the drive base.
  - Right Trajectory: trajectory for the right side of the drive base.
  
- **Swerve Drive:**
  - Front-Left Trajectory: trajectory for the front-left motor of the drive base.
  - Front-Right Trajectory: trajectory for the front-right motor of the drive base.
  - Back-Left Trajectory: trajectory for the back-left motor of the drive base.
  - Back-Right Trajectory: trajectory for the back-right motor of the drive base.