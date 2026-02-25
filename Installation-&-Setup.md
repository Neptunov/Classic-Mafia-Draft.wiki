# Installation & Setup
This guide covers everything you need to get the Classic Mafia Draft App running on your local network. Because this application acts as a local server, you will run the backend on a primary PC (the "Host") and connect your tablets, phones, and OBS software to it via Wi-Fi.

### 🛠️ Prerequisites
Before downloading the app, ensure your Host PC has the following installed:

* [Node.js](https://nodejs.org/) (v18.0 or higher recommended)
* Git (for cloning the repository)

## 🚀 Step 1: Download & Build
1. Open your terminal or command prompt.
2. Clone the repository to your local machine:
`git clone https://github.com/Neptunov/Classic-Mafia-Draft.git`
`cd Classic-Mafia-Draft`
3. Install the required dependencies in both \server and \client directories:
`npm install`
4. Build the React frontend for production:
`cd client`
`npm run build`

## ⚙️ Step 2: Booting the Server
Start the Node.js backend server. From the root of the repository folder, run:
`npm run start`

When the server successfully boots, it will automatically detect your network adapter and print your access links directly in the terminal:

`=== 🃏 MAFIA TOURNAMENT SERVER LIVE (v0.2.0) ===`
`Admin PC:   http://localhost:3000`
`LAN Access: http://192.168.x.x:3000`
`=======================================`

Keep this terminal open; closing it will shut down the tournament server.

## 🔐 Step 3: The Initial Security Setup
The first time you boot the application, it will recognize that no Master Admin Password exists.
1. On your Host PC, open your web browser and navigate to the Admin PC link: http://localhost:3000
2. You will be automatically redirected to the Setup Screen.
3. Create your Master Password. This hashes securely into a local store.json file on your machine.
4. **Do not lose this password.** You will need it to access the Admin Console, verify streams, and perform factory resets.

## 📱 Step 4: Connecting Tournament Devices
Once the Master Password is set, the lobby is officially open.
Take your player tablets, Judge iPads, or stream PCs, open their web browsers, and navigate to the **LAN Access** URL that your terminal provided in Step 2.
All devices will initially join as **Unassigned**. The Tournament Organizer must now log into the Admin Console on the Host PC to authorize these devices as Players, Judges, or Streams.