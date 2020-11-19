|Version|Date|Changes
|---|:---|:---|
0.1.0|10/27/2020|Users can select a U.S. state and county, press submit, and see COVID stats for the selected location.
0.2.0|11/04/2020|The users last selected location is saved to a Room database and retrieved when the user re-opens the app. Loading background added. Re-select location button added. Fixes issue where API calls were made upon selecting a county, rather than being made when clicking "Submit".
0.3.0|11/10/2020|Adds error message when querying data without a connection, loads new COVID data if existing snapshot and its been at least one hour since APIs last queried, updates fragment to fragment communications with callbacks and interfaces, fixes bug where clicking the square Android button would cause the app to crash, adds card layout.
0.4.0|11/18/2020|Adds graph to risk detail fragment, fixes capitalization in a few places, puts location maps and api calls into the View Model