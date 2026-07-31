# Robot Control Panel

A web-based control panel to remotely control a robot using a MySQL database.

## How It Works
The website has a control pad with 5 buttons (forward, backward, left, right, stop).
When a button is pressed, the command is sent to the server, which converts it
into a single character and stores it in the database. An external controller
(such as an ESP32) periodically reads this character from the database and
executes the corresponding movement.

## Files
- **index.html** — The user interface (control pad)
- **update_command.php** — Receives the pressed button name, converts it to
  a letter (f, b, l, r, S), and updates the database- **get_state.php** — Reads the last stored command from the database
  (used by the robot to fetch the current command)
- **db.php** — Database connection settings (placeholder values here;
  replace with real credentials before deployment)
- **setup.sql** — SQL commands to create the `robot_state` table and
  insert the initial row

## Setup Steps
1. Create a MySQL database on a hosting provider (InfinityFree)
2. Run setup.sql via phpMyAdmin to create the table
3. Update db.php with the real connection credentials4. Upload the files to the htdocs folder on the hosting server
5. Test the website in the browser and confirm the database updates
   when a button is pressed

