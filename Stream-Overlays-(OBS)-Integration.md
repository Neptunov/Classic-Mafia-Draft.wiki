# Stream Overlays (OBS) Integration
The Classic Mafia Draft App is built with live broadcasting in mind. Instead of pointing a physical camera at the table, the app generates a high-fidelity, transparent 3D cinematic reveal that you can pull directly into your streaming software.

The server automatically detects OBS Studio and configures a transparent, secure overlay that protects tournament integrity while providing a premium viewer experience.

## 🎥 Step 1: Adding the Browser Source in OBS
To get the draft tray onto your stream, you need to add it as a standard Browser Source in OBS Studio.
1. Open OBS Studio and select your desired Scene.
2. Under the Sources dock, click the + (Add) button and select **Browser**. 
3. Name the source (e.g., "Mafia Draft Overlay") and click OK.
4. In the properties window, enter the **LAN Access** URL provided by your Node.js server terminal (e.g., `http://192.168.x.x:3000`).
5. Set the **Width** to 1920 and the **Height** to 1080 (or match your base canvas resolution).
6. **Important**: Check the box that says "Shutdown source when not visible". This ensures the socket disconnects cleanly when you change scenes.
7. Click OK. The source will **not** be transparent yet; it will display a connection helper screen on your canvas indicating that it is waiting for Admin verification.

## 🔐 Step 2: Verifying the Stream in the Admin Console
For security, the server does not immediately broadcast secret roles to any device that connects. It places new OBS sources into a waiting room.
1. Open the **Admin Console** on your Host PC.
2. Navigate to the **Stream Overlays** tab on the left sidebar.
3. Because the server reads the connection's User-Agent, you will see a new device listed automatically as **Stream Request (OBS Studio)**. It will be marked in red as **Pending Verification**.
4. Use the dropdown menu beneath the request to assign this stream to your active tournament Room.
5. Once assigned, the connection helper screen in OBS will vanish, and the source will become fully transparent. The overlay is now securely tethered to that specific table's draft.

## 📐 Step 3: Dynamic Layout Alignment
Tournaments often have complex overlay graphics. To accommodate this, the app allows you to push the 3D card reveal to different sides of the screen dynamically.
Once your stream is verified, the Admin Console will display layout controls for it:
* **Center (Default):** The card floats dead-center on the screen. Best for full-screen draft phases.
* **Left:** Pushes the card to the left third of the screen.
* **Right:** Pushes the card to the right third of the screen.
Clicking any of these buttons will prompt a confirmation, and then instantly animate the card's position on your live OBS canvas without needing to refresh the browser source. The system also remembers this alignment if the server reboots.

## 🎭 What the Audience Sees
The stream overlay works in perfect synchronization with the Player tablets and the Judge dashboard.

### The Broadcast Flow:
1. **Idle State:** While the tray is locked or players are deciding, the OBS source remains completely transparent.
2. **The Reveal:** When a player taps a card, a dark cinematic vignette fades in over your OBS canvas, and the physical card flips to reveal the role.
3. **The Dismissal:** The card remains on screen until the player clicks "I MEMORIZED IT" on their tablet, or the Judge clicks "Close Active Card" on their dashboard. The vignette then fades out, returning to a transparent screen.