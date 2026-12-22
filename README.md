# TideSlate

Software updates for a round tide clock. The clock checks this folder every few minutes and installs new versions by itself.

- `latest.txt` names the newest version. It is signed, and the clock ignores anything that isn't.
- `tideslate-VERSION.bin` is the software itself.

Tide times come from NOAA. They are for planning a day of fishing, not for navigation.
