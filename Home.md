# Getting Started

This repo is actually just a collection of interdependent Bash scripts that I wrote for purpose of performing tape backups at my home.  While this was happening, I practiced my ability to write bash scripts and learned to control the tape drive. Please keep this project repo's maturity in mind. **I will not be responsible for any data loss/damage incurred.**

- First of all, (I repeat) the scripts are not mature in **ANY WAY**! If you don't understand the scripts, I suggest that you **AVOID** this project!  **USE AT YOUR OWN RISK**.
- Also, please consider tape drives, backup media and other backup hardware to be heavy machinery.  Use with caution!
- There is no way, as I am aware, to recover data from a tape that had been erased or written over. Use with caution!
- **Data loss is imminent.** Please spend time to run tests (backup, recovery, disaster) in non-production environments with unimportant media/data first to determine if these scripts are right for your environment.
- The scripts in this repo use tar, mt, and tapeinfo to control the drive and read data from tape.  Even though the scripts may **seem** to work for me, YMMV.
- The scripts were built with the specific usage on the Dell Powervault LTO-4 (miniSAS edition) in mind. YMMV.
- I repeat **AGAIN**, the scripts are not mature in any way! If you don't understand the scripts, I suggest that you avoid this project!  **USE AT YOUR OWN RISK**.
