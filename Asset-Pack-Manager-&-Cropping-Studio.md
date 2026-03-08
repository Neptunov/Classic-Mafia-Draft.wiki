# Asset Pack Manager & Cropping Studio

The Classic Mafia Draft application features a Custom Asset Engine. Instead of forcing users to replace files deep inside application folders, the server handles all textures dynamically using `.mafpack` archives. 

This guide explains how to manage, swap, and create your own tournament texture packs directly from the Admin Dashboard.

## 1. The Live Preview
Located in the **Settings** tab of the Admin Panel, the Live Preview window shows you exactly what the players and the stream audience will see. 

It dynamically renders a mini-tray featuring the active background and a 5-card layout (including face-down card back and each one of the face-up roles) so you can verify your textures look perfect before the tournament begins.

## 2. Managing Active Packs
You can change the look of the game instantly, even while players are connected. 
1. In the **Settings** tab, locate the **Select Active Pack** dropdown.
2. You will see two categories:
   * **Official Default Packs:** Base game textures included with the software (e.g., `fiimdefault.mafpack`).
   * **Custom Community Packs:** Packs you have created or imported.
3. Select a pack and click the green **Save Settings** button at the bottom of the page. The server will instantly extract the textures and push the update to all connected tablets and OBS overlays.

## 3. Importing and Exporting
You can share your custom themes with other tournament organizers!
* **To Export:** Look under the "Export Installed Packs" list. Click **Download** next to any custom pack to save the `.mafpack` file to your computer.
* **To Import:** Click the green **Import .mafpack** button at the top of the Pack Manager. Select a `.mafpack` file from your computer, and it will instantly become available in your dropdown menu.

---

## ✂️ The Cropping Studio

The built-in Cropping Studio allows you to upload raw images and frame them perfectly in the browser.

### Image Requirements
* **Tray Background:** Must be at least **1280x720 pixels**. High-resolution desktop wallpapers work best.
* **Role Cards / Card Backs:** Any size or aspect ratio. The studio will automatically lock the cropping tool to a standard Card ratio (2.5:3.5) for you to frame.

### How to Compile a New Pack
1. Navigate to the **Compile New Pack (Asset Studio)** section at the bottom of the Settings tab.
2. Click **Upload** next to the asset you want to change (e.g., *Citizen Face*).
3. Select an image from your computer. 
4. A cinematic dark overlay will appear. Drag the image to pan, and use the slider at the bottom to zoom. 
5. When the face or logo is perfectly framed inside the highlighted box, click **Save Crop**. 
6. The asset will get a green checkmark `✓` indicating it has been optimized to WebP and saved to the server's temporary vault.
7. Once all 6 assets are uploaded, fill in the **Pack Name**, **Author Name**, and **Version** at the bottom.
8. Click **Compile & Save .mafpack**.

The server will bundle your cropped images into a new `.mafpack` archive, clear the temporary vault, and make your new creation instantly available in the Active Pack dropdown!