# Tournament Modes Explained
The Classic Mafia Draft App is designed to adapt to the physical hardware you have available at your venue. Whether you are running a casual local game with a single iPad or a high-production tournament with dedicated screens built into the table, the app scales to fit your needs.
There are two primary ways to run a draft: Shared Tablet Mode and Single Device Mode.

## 📱 Mode 1: Shared Tablet Mode (The Default)
This is the standard, out-of-the-box configuration. It is the easiest to set up and requires the least amount of hardware.

### How it Works
A single physical device (usually a tablet or a large phone) acts as the central "Velvet Tray." This device is passed around the table from player to player as the draft progresses.

### Setup Instructions
1. Have your players' device connect to the lobby.
2. In the Admin Console, locate the device in the **Connected Devices list**.
3. Assign its role to **Player**.
4. Leave the "Single Device Mode" checkbox **unchecked** in the Table Settings.
5. Lock the roles and start the draft from the Judge device.

### The Draft Flow
* The Judge clicks **Unlock Tray**.
* The player currently holding the tablet taps a card.
* The 3D cinematic reveal plays on the tablet (and the OBS stream overlay, if connected).
* The player taps **I MEMORIZED IT**, which hides the card and re-locks the tray.
* The tablet is physically passed to the next player, and the Judge unlocks the tray again.

## 🎛️ Mode 2: Single Device Mode
This is the advanced configuration used for high-end broadcasts where every player has their own dedicated device (either handed to them or embedded in the physical table in front of their seat).

### How it Works
Instead of passing a tablet, all 10 players look at their own screens. The app enforces strict turn-based logic: a player can only interact with the draft tray when it is explicitly their seat's turn.

### The 10-Player Strict Lock Constraint
To maintain tournament integrity, Single Device Mode has a rigid safety constraint: **The Admin cannot lock the roles or start the draft until exactly 10 devices have been connected, assigned as Players, and given unique seats (1 through 10).**

### Setup Instructions
1. Have all 10 player devices connect to the lobby.
2. In the Admin Console, assign all 10 devices the **Player** role.
3. Check the **Single Device Mode** box in the Table Settings.
4. A new dropdown will appear next to each Player in the device list. Assign each device its physical seat (Seat 1 through Seat 10).
5. Once all 10 seats are uniquely assigned, click **Lock Roles**.

### The Draft Flow
* The draft tray appears on all 10 player devices, but it is "Locked" for everyone.
* When the Judge unlocks the tray for Turn 1, only the device assigned to **Seat 1** will become active.
* Seat 1 picks a card. The cinematic reveal happens only on Seat 1's device (and the public OBS stream). Seats 2-10 will only see that a card was removed from the tray.
* Once Seat 1 memorizes their role, the Judge unlocks the tray for Turn 2, and the power shifts to the Seat 2 device.

## 👻 Testing with Phantom Players
Testing a 10-device setup by yourself is practically impossible. To help Tournament Organizers configure their streams and test Single Device Mode without needing 10 physical phones, the app includes a **Phantom Player Engine**.

### How to use it:
1. Toggle **Global Debug Mode** ON in the top header of the Admin Console.
2. Create a table and check the **Single Device Mode** box.
3. A blue **Spawn Phantom Players** button will appear.
4. Clicking this will instantly generate virtual players to fill any empty seats at the table.
5. You can now Lock Roles and run a simulated draft from your Judge device.
6. Turning off Debug Mode or unchecking Single Mode will automatically despawn all Phantoms.