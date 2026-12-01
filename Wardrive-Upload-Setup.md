# Set up wardrive uploads

Marauder saves wardrive logs locally. Uploading is a separate action after a session; it needs a network connection and credentials for each service you choose. A valid GPS fix is required for a device to enter the log. Start with [GPS and wardriving](Location-and-Wardriving) if the log is empty.

## Get service credentials

- **WiGLE:** Sign in at [WiGLE](https://wigle.net/) and open [your account page](https://wigle.net/account). Copy the **API Name** and **API Token** shown there. Use those two values, rather than your website password.
- **WDGWars:** Register or sign in at [WDGWars](https://wdgwars.pl/) and generate an API key in your profile. Its [integration guide](https://www.wdgwars.pl/press) describes the profile key and CSV upload.

On the Cardputer, open **Device → Accounts & Uploads**. Select **WiGLE API name**, **WiGLE API token**, and/or **WDGWars API key** and enter each value. Press `Enter` to save or `Esc` to cancel. Do not put credentials in a screenshot or issue.

For USB import, create plain-text files named `wigle_api_name`, `wigle_token_key`, and/or `wdg_wars_api_key` at the USB drive root, with one credential value per file. Open **Import credentials**, select the drive and the fields to import, then remove the files from the USB drive when finished. The app stores the resulting values in owner-only local configuration files. See [Device settings and files](Device-Settings-and-Files) for the rest of the account controls.

## Check and upload

1. Connect the Cardputer to a network. Under **Device → Accounts & Uploads**, run **Check WiGLE login** or **Check WDGWars key**. **Valid** confirms the saved credential; **Invalid** means the service rejected it; **Unavailable** can mean the service or network could not be reached.
2. Open **Device → Files & Storage → Wardrive logs**. Select a `wardrive_*.csv` file and press `Enter` for its size, date, and separate upload states.

   ![Wardrive log browser with separate WiGLE and WDGWars states](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-logs-list.png)

   ![Details for a previously uploaded wardrive log](https://raw.githubusercontent.com/wiki/justcallmekoko/Marauder-CardputerZero/images/wardrive-log-detail.png)

   *These screenshots show saved log metadata and confirmed upload states; no credential or row contents are shown.*
3. Press `U` to send that file to WiGLE, `W` to WDGWars, or `B` to both. Press `A` to send all pending service destinations across saved logs. Confirm the action when prompted.
4. Follow the transfer and batch progress. **Sent 100%** means the bytes reached the server, while the app may still be waiting for a response. **Uploaded** is confirmed. **Queued** means WDGWars accepted a job whose processing is not yet confirmed; it is not counted as a confirmed upload.

The app converts its local CSV to WiGLE 1.6 for upload and retains the original log. The **Upload policy** defaults to Manual. A trusted Wi-Fi profile can restrict uploads to that connection; neither policy starts uploads automatically. Logs and uploads contain real network identifiers and precise GPS coordinates even when **Censor display** masks the screen.
