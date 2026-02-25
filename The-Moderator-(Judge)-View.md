# The Moderator (Judge) View
The Judge View is the live control center for the tournament moderator. While the Admin Console is used for pre-game setup and routing, the Judge View is specifically designed for actively running the draft, tracking roles, and handling player errors in real-time.

## 🛡️ Accessing the Judge Dashboard
To access the Judge View, you must first be authorized by the Tournament Organizer:
1. Connect your tablet or laptop to the lobby URL (e.g., `http://192.168.x.x:3000`).
2. The Admin will locate your device in the Admin Console and assign you the **Judge** role.
3. Once assigned, your screen will automatically transition to the Moderator Dashboard.

## 🚦 Phase 1: Pre-Draft
Before the draft begins, the Judge dashboard will display a waiting screen.

### Starting the Draft:
1. You must wait for the Admin to configure the table and click **Lock Roles**.
2. Once the roles are locked, a **Start Draft** button will illuminate on your screen.
3. Clicking this button triggers the server to shuffle the 10-card deck and deal them face-down to the virtual Velvet Tray.
4. The draft timer will officially begin tracking.

## 🔄 Phase 2: The Active Draft Loop
The core responsibility of the Judge is to manage the flow of the draft to ensure the stream overlay and player tablets stay perfectly synchronized.

### The Turn Sequence:
1. **Unlock the Tray:** Click the Unlock Tray button. This allows the active player to tap a physical card on their tablet.
2. **Monitor the Pick:** Once a player taps a card, the tray automatically re-locks. The Judge dashboard will instantly update to show which seat picked which card.
3. **Wait for Memorization:** The player must tap "I MEMORIZED IT" on their screen to clear the cinematic overlay and stream broadcast.
4. **Repeat:** Once the overlay clears, unlock the tray for the next player.

### 🎨 Color-Coded Tracking
To make live moderation effortless, the Judge's Results Board automatically color-codes the drafted roles as they are revealed:
* **Red/White:** Standard roles (Citizen, Mafia).
* **Gold:** Power roles (Sheriff, Don). This allows the Judge to immediately identify when the key active roles are off the board.

## ⚠️ Phase 3: Advanced Controls (Error Handling)
Live tournaments are chaotic. Players forget to press buttons, tablets disconnect, or someone takes too long to pick. The Judge View includes specific tools to handle these edge cases without breaking the broadcast.

### 🎯 Force Pick (AFK Handling)
If a player is disconnected or refusing to pick a card, the Judge can click **Force Pick**.
* The server will instantly and randomly select one of the remaining face-down cards on the tray.
* The cinematic 3D reveal will trigger automatically on the stream and the assigned player's tablet.

### 🛑 Remote Card Dismissal
Sometimes a player will tap their card, look at it, and set the tablet down without clicking "I MEMORIZED IT." This leaves the card awkwardly floating on the public stream.
* The Judge can override this by clicking **Close Active Card**.
* This commands the server to instantly wipe the cinematic overlay from both the player's tablet and the public broadcast, clearing the screen for the next turn.

### 🧨 Draft Reset
If the draft is completely compromised (e.g., a player got to choose twice), the Judge can click **Reset Draft**.
* This instantly aborts the current session.
* The draft timer stops, the virtual deck is wiped, and the tray is cleared.
* The table returns to the Pre-Draft phase, waiting for a new shuffle. (Note: The Admin's table settings, like Single Mode, are safely preserved during a reset).