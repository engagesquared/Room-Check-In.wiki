[[_TOC_]]

# Background
The Check-In App is an app for recording a meeting's attendee and visitor attendance for a specific room. The app integrates with Azure Active Directory to synchronise user, meeting and room information. Users can check themselves in and their guests using QR code scanning, or by searching for a room name. If an attendee is checking into a room for an upcoming event where that room has been booked, the attendee list will automatically populate, allowing for a seamless experience.

If a Room is configured in AAD with a max capacity, the app will not allow the check-in to continue if the number of attendees is greater than the total capacity. 

In the event of a COVID outbreak or an instance where contract tracers need to check attendance data, a PowerBI report connects to the storage and allows an Admin to filter check-in data by user, room and time.

# Installation
1. Click the Apps menu from the Teams rail (left-hand menu on the Desktop)
2. Click the Built for your org link
3. Click **Room Check-in** app
4. Click Add to add the Personal App.

# Checking-in
Users can check into a room either via scanning a QR code, or by searching for a room name.

Anyone can check themselves in, as well as other meeting guests. Checking-in is usually handled by the meeting host, but it's not a requirement.

## Finding rooms

### Finding a room using the search tool
1. Open Teams
2. Open the Room Check-In app from the Teams app rail (left-hand side bar).
3. In the search-box, type in the name of the room.
  _Note: The spelling of the room name must match exactly the Room's Display Name in AAD._

The room check-in screen will open. 

### Finding a room using a QR code
On a mobile device using the iOS or Android Teams app, you can use the camera to scan a QR code to open the room's check-in screen.
1. Open the Teams app
2. Open the Room Check-In app from the list of apps. _Note: you may need the click the **...More** option at the bottom of the screen to expand the list of total apps._
3. Tap the _Or Scan a QR Code_ link to open the camera
4. Focus your camera on the QR code. Ensure the camera is level and straight, and there is sufficient lighting. _Tip: Try turning the flash on to get a better view of the QR code._

Once the scan is successful, the room check-in screen will open.

## Checking-in
Once you have opened your room on the app, you can continue with the checking-in process. If you are an attendee of an upcoming meeting, the other meeting attendees will be automatically added to the list of people you can check-in.

All you need to do to complete the check-in is to mark each attendee with a tick and tap the Check-In button.

### Adding additional users
If you need to check-in co-workers who weren't on the original meeting invite list, you can add them at the time of checking-in.

From the room check-in screen:
1. Click the **+ Add another person** link
2. In the **Name** field, search for the new attendee. This field will only return a list of users within your organisation. If you need to add someone outside your organisation, see the [Adding visitors](#Adding-visitors) section of this user guide.
3. Click the name of the person attending. The email address and mobile phone from the AAD profile will be added to the form.
4. Click the **Save** button to add the user.

### Adding visitors
You can also add attendees to a meeting that aren't from your organisation.

### Checking into a room without a pre-booked meeting

# Administration

## Auditing and Reporting

### Configuring the PowerBI Report

### Adding the report to an Admin Team as a channel tab

## Generating new Room QR Codes

## Adjusting Room Capacity