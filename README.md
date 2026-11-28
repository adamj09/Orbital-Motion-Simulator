# About
## Purpose
A program that produces solutions to two-body problems, and renders those solutions in three dimensions.

For simplicity's sake, one body is considered to have a much greater mass than the other. This means that only the larger body produces an effect on the smaller body (never vice-versa), and so the program is primarily useful for modelling orbits of small satellites (like artificial satellites or relatively small natural objects).

Only stable, elliptical orbits are supported.

## Features
- Real-time rendering of celestial bodies' positions over time (simultaneous rendering of multiple solutions);
- Acceleration of the progression of time and ability to set time;
- Ability to set all orbital parameters;
- Real-time rendering of orbital paths and the changes made to paths as orbital parameters are modified;
- Multi-threaded calculation of celestial bodies' positions over time, and instanced rendering. This means that (in theory and general practice), the addition of celestial bodies to the simulation should not negatively impact the time it takes to compute their positions;
- Ability to save/load solutions;
- User-friendly UI.

# Running the Program
Requires Java 25 or higher to run.
To run, download the .zip file from releases. Extract, and run the jar file.
This *should* run on any Windows, Linux, or macOS machine, however, macOS hasn't been tested.

## Media
Screenshot of this cute little program:

<img width="1920" height="1080" alt="oms-ss" src="https://github.com/user-attachments/assets/8f2960ac-ae30-432c-91cd-ba2c81370d10" />
