# The Admin Console
The Admin Console is the central command hub for the Tournament Organizer. From this dashboard, you can create draft tables, monitor live progress across multiple games, assign devices to their correct roles, and manage the security of the server.

## 🔐 Accessing the Console
To access the Admin Console, navigate to the Host PC's local IP address (or http://localhost:3000 if you are managing it directly from the Host machine).
1. The server will intercept your connection and prompt you for the **Master Admin Password** that you created during the initial setup.
2. Enter the password to unlock the dashboard.

## 🌍 The Global Overview
When you log in, you will land on the Global Overview tab. This is your birds-eye view of the entire tournament.

### Creating a Table
To start a draft, you must first create a "Room" (a digital table).
1. On the left-hand sidebar, locate the **Create Table** input field at the bottom.
2. Type a unique name for the table (e.g., `TABLE-1`, `FINALS`, or `MAIN-STAGE`).
3. Click the + button.

### Reading the Overview Plates
Once a table is created, it generates an Overview Plate on your dashboard. This plate provides live telemetry for that specific room:
* **Live Timer:** Tracks exactly how long the current draft has been running.
* **Connection Stats:** Displays the real-time count of connected Players, Judges, and Stream Overlays.
* **Draft Status:** A color-coded indicator showing if the table is Roles _Unlocked (Red)_, _Waiting for Draft (Green)_, _Draft in Progress (Blue)_, or _Draft has Ended (Gold)_.

## 🎛️ Detailed Table Management
Clicking on any active table (either from the Overview plate or the sidebar) opens its detailed management view. This is where you configure the specific rules and devices for that game.

### 1. Table Settings
* **Single Device Mode:** Check this box if your tournament provides a dedicated tablet for each of the 10 seats. (See the _Tournament Modes Explained_ wiki page for strict lock constraints).
* **Lock Roles / Unlock Roles:** Click this button to seal the table configuration. Once locked, the Judge can officially start the draft.

### 2. Connected Devices
Every tablet or phone that connects to your server joins as "Unassigned." The Admin must manually authorize them:
* Locate the device in the list (you can verify it by checking the displayed IP address against the physical tablet).
* Use the dropdown to assign it as a **Player** or a **Judge**.
* If _Single Device Mode_ is active, a second dropdown will appear allowing you to explicitly assign that Player to **Seat 1 through 10**.

### 3. Live Monitoring (Mini-Tray & Results)
As the draft occurs in the physical room, the Admin Console tracks it silently:
* **Live Draft Tray:** A miniature version of the player's velvet tray. As cards are picked in real life, they instantly grey out on your screen.
* **Draft Results:** A live, color-coded list showing exactly which seat pulled which role.

## 🛠️ Global Debug Mode
In the top header of the Admin Console, you will find the Global Debug Mode toggle. This is a powerful testing tool used to verify your stream overlays and hardware setups before the tournament begins.

### What it does:
* Instantly flips all face-down cards on the Admin Mini-Tray face-up, allowing you to see the exact deck order.
* Displays massive "DEBUG MODE ACTIVE" warning text on all connected Player tablets and activates the same indicator at the top right of every other page to prevent organizers from accidentally running a real tournament in debug state.
* **Phantom Players:** Unlocks the ability to spawn 10 virtual "Phantom Players" into any Single-Mode table, allowing you to test the strict 10-player locking sequence without needing 10 physical phones.

_Note: As a strict safety constraint, the server will block you from toggling Debug Mode if any table is currently in the middle of an active draft._

## 🛡️ Security & Access Tab
If you suspect a player or unauthorized user has learned your Master Password, you can rotate it instantly without taking the server offline.
1. Navigate to the **Security** tab on the left sidebar.
2. Enter your Current Password.
3. Enter and confirm your New Master Password.
4. Click **Rotate Password**. The encrypted `store.json` file is immediately updated.