# EidLocalBridge

EidLocalBridge is a small helper application that enables communication between your browser and your local eID (electronic identity) reader. It runs locally on your computer and allows websites that support it to securely interact with your eID.

Because this application is downloaded from the internet and not distributed through an app store, your operating system may block it the first time you run it. Follow the instructions below to install and allow the application on your system.

---

## Windows Installation

1. Download **`EidLocalBridge.exe`** from this repository.
2. Place the file in a location where you want to run it (for example your Desktop or Downloads folder).
3. Double-click **`EidLocalBridge.exe`**.

### If Windows blocks the application

Windows may display a **Microsoft Defender SmartScreen** warning.

1. Click **More info**.
2. Click **Run anyway**.

If Windows still blocks the file:

1. Right-click **`EidLocalBridge.exe`**.
2. Click **Properties**.
3. In the **General** tab, check **Unblock** at the bottom.
4. Click **Apply**, then **OK**.
5. Run the application again.

---

## macOS Installation

1. Download the **`EidLocalBridge`** binary from this repository.
2. Move it to a convenient location, such as your **Applications** folder.
3. Open **Terminal**.
4. Navigate to the directory containing the file.
5. Make the file executable (if necessary):

```bash
chmod +x EidLocalBridge