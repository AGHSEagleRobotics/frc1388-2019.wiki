Updating code during a competition calls for extra discipline, to ensure that a known version of code is on the robot during any match.
Knowing which version of software is on the robot is important so that you know which versions of code worked well, and which had issues that need to be resolved.
It's common, for example while reviewing matches at the end of the day, to look at specific software changes which worked well - or not - to know what software modifications to apply before subsequent matches.

Here are some guidelines to ensure that a programmer can determine which version of software was on the robot in any given match.

* **Always deploy committed code to the robot.**  

  While testing code changes, code which is not committed may be deployed to the robot.  This is fine.

  However, when done testing, and especially _**before every match**_, make sure the robot has a committed version of software.

  This is important because any uncommitted code cannot be reproduced / analyzed later.

* **Utilize USB Logging**  

  The robot software includes logging code which reports version information (git commit, build date/time, etc), as well as match info (event, match number, etc).
  So if _committed_ code is on the robot, _and_ a flash drive is on the robot, _and_ the robot logs are saved for later use, the exact code used on any given match can be determined.

* **Tag your commits**  

  Every match has a unique identifier, which is a combination of the event, round, and match number.
  This info can be used to tag a commit.
  When commits are tagged, it's easy to find the code that was on the robot in any given match.

  A standardized tag format should be used to avoid confusion.

  Format:  `EEEE_t##`  
  Where:  
    `EEEE` = Event code (CAFR = Central Valley Regional; NVLV = Las Vegas Regional)  
    `t` = type (q = qualification; qf = quarter-final; sf = semi-final; f = final)  
    `##` = match number (always displayed on FRC audience displays, for instance)

  Examples:  
  `CAFR_q13` = Fresno qualifier match 13  
  `NVLV_f1` - Las Vegas final match 1  

While these strategies work great and may seem like overkill, competition pressure often leads to hurried work and loss of version control.
Keeping a disciplined mindset and following these guidelines may end up saving you grief during the heat of competition.
Trust me, I've seen both extremes.

* Example workflow when updating robot code:
 1. Make changes to code
 1. Deploy to robot
 1. Test changes
 1. When satisfied, commit your changes
 1. **Deploy the committed code to the robot**  
    Do not skip this step!
 1. When the robot leaves the pit for a match, tag the new commit with that match's information.
