# Screw-Driving Robot Cell

Interactive 3D animation of a two-station cobot cell that fastens screws into a mobile printer.

**Live demo:** https://shams888.github.io/Screw_Driving_Robot/

- **Station 1:** FR3 #1 holds the open printer; RB5 #1 locates the top holes with a D405 camera and drives chute-fed screws.
- **Station 2:** FR3 #2 flips the printer and holds it; RB5 #2 measures the surface tilt from D405 depth (ROI outlier filtering on the rubber-foot seats), corrects its tool pose, and drives the back screws.
- An indexing conveyor moves every printer one station per cycle; overhead Omron cameras confirm each printer when the belt stops.

Recorded footage of the real cell plays beside the 3D model (**Real footage** button; **Enlarge** for a bigger view), so the simulation can be compared with the physical setup.

Use the **Tilt correction** button to compare corrected and uncorrected screwing. Built with three.js; runs in any modern browser.
