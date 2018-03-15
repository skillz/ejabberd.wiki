# To run
* http://buildz.skillz.com/job/TS/job/Gatling/job/TsungStagingtests/
* This is going to hit staging by default.

# Information
* arrivalrate in arrivalphase - users per second.  18 is when it crashes
* file_server - grabs people from the csv
* cxv is userid and auth token.
* Can do heavy/light load.  heavy 10% of the time, super chatty.
* Light load joins random room.  Heavy joins 81 room.
* Lots of rooms are being created.
  * Direct messages are much more efficient overall, but we use alot of muc rooms

# Things to consider
* Right now we use CPU optimized instances.  But we have a TON of muc rooms.  We should maybe switch to a memory optimized issue.  This would effect performance, but keep this in mind if we ever run into those problems.