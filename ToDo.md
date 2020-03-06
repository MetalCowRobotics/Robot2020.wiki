# Logs
- check logs for CPU utilization
- check logs for power utilization
 
# Driver Station
- need to pick and set up a driver station
- need to add the vision tuning dashboard to drivers station so we can do field tuning if needed
- one Lenovo and one cowtop have bad Wi-Fi - not sure we need Wi-Fi for drivers station
- last year’s drivers station I believe the battery does no hold power, I believe the same is true for one of the Lenovo's
- White Acer is loaded for scouting and does not have an Ethernet port that works
 
# Vision
- get two cameras sorted out so we have a drivers feed and targeting
- determine what gets sent in distance and yaw when cannot target so we can respond
- tune distance (do we need to re-calibrate with the camera?)
 
# RoboRio
- check for WPI and CTRE updates
- update if there are any
 
# Shooter
- test the prepare to shoot updates that it only runs the sets once
- add calculate drum speed right now there is no variance in the speed
- update shoot when ready to only look for atSpeed() - test this to make sure it works properly
 
# Hood
- [x] make sure the hood adjustment works when not in "prepare to shoot"
- [ ] figure out when to reset the adjustments
- [ ] tune calculations
 
# Add String POT 
- [x] incorporate it into the code
 
# Dashboard
*these are constants to be added (negative would subtract) from the presets if the balls or vision is behaving differently*
- [x] hood adjustment in tic and incorporate into code
- [x] turret adjustment and incorporate into code add to yaw for targeting
- [x] speed adjustment add to speed used to determine correction

*these should be added to a single put method in robotdashboard and called from robot init*
*three get methods should be added to robotdashboard and each system should call it to get their adjustment*
## turret start position
- add the position that we started the turret at so code can adjust the code for the soft limits
 
# Autonomous
- [x] get shootBall working
- [ ] determine how to detect that a ball was shot
- [ ] get shoot and go working (first iteration should be shoot from the forward position and drive off backwards **we need this ASAP**)
- [x] add turn turret command
- [ ] test turn turret
- [ ] curvature drive
 
### Autonomous iterations
1. shoot and go shoot forward three times and then drive backwards (if we cannot tell when balls are shot just add a timer to shootball and run for x seconds and then stopShooter)
2. shoot and gather
- start turret at the left side with intake aimed at safe zone balls
- shoot three balls
- *parallel* deployAndrunIntake
- *parallel* drive to balls
- *parallel* rotate turret to shoot from back
- shoot balls we gathered
 
# document new features of robot - [see wiki page](https://github.com/MetalCowRobotics/Robot2020/wiki/Documentation-for-book)
 
# document code - [see wiki page](https://github.com/MetalCowRobotics/Robot2020/wiki/Code-documentation)
 
# document electrical
 
# finalize control mappings documentation
 
# print CAD for book
 