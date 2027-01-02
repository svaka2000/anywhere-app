# AnyWhere

Change your iPhone's GPS location, from your Mac or on the iPhone itself. Jump anywhere in the world, drive a route on
real roads, or steer with a joystick. Press **Stop** and your real location comes back.

**[Download for Mac](https://github.com/svaka2000/anywhere-app/releases/latest/download/AnyWhere.dmg)** ·
**[Download for iPhone](https://github.com/svaka2000/anywhere-app/releases/latest/download/AnyWhere.ipa)** (a computer has to put it on the iPhone, see part 2)

![The Mac app driving a loop on real roads, following the iPhone's blue dot](img/mac-app.png)

| Go to a place | Plan a trip |
|:---:|:---:|
| <img src="img/teleport.jpg" width="320" alt="The iPhone app with the location at the Eiffel Tower"> | <img src="img/route.jpg" width="320" alt="The iPhone app with a three-stop trip in Tokyo"> |

This page only has the finished apps. AnyWhere looks here for new versions by itself.

## Set up AnyWhere, start to end

You need a Mac with Apple silicon (M1 or newer) and macOS 14 or newer, an iPhone, and a cable that carries data. It doesn't run on Intel Macs.

### 1. Change your iPhone's location from the Mac

1. Download [AnyWhere-2.8.1.dmg](https://github.com/svaka2000/anywhere-app/releases/download/v2.8.1/AnyWhere-2.8.1.dmg), open it and drag **AnyWhere** onto **Applications**.
2. Open AnyWhere. macOS says it can't verify the app, because it isn't from the App Store. Open **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**. You do this once.
3. In the checklist, click **Install** next to the helper tool.
4. Plug in the iPhone, unlock it and tap **Trust**.
5. On the iPhone, turn on **Settings ▸ Privacy & Security ▸ Developer Mode**. It restarts. Unlock it and tap **Turn On**.
6. Click a place on the map, then **Teleport**. **Stop** brings your real location back.

If you only use AnyWhere from the Mac, you're done.

### 2. Use it on the iPhone alone (beta, iOS 17 or newer)

1. With the iPhone plugged into the Mac, open AnyWhere there and choose **File ▸ Set Up AnyWhere on iPhone…**.
2. Sign in with your Apple ID (a free one is fine), leave **Renew it by itself, without the cable** ticked, and click **Install**. If Apple sends a code, type it in. Your password is only used to sign in to Apple and isn't saved unless you tick that.
3. On the iPhone, open **Settings ▸ General ▸ VPN & Device Management**, tap your Apple ID and tap **Trust**.
4. Open AnyWhere and tap **Set Up This iPhone**, then **Get Clash Mi**. It's a free VPN app from the App Store that lets AnyWhere work without the Mac.
5. Back in AnyWhere, tap **Add the Profile**. Clash Mi opens with it filled in. Tap **✓** at the top right.
6. Back in AnyWhere, tap **Connect** and allow the VPN when iOS asks. AnyWhere checks the step off by itself once it's on.
7. Choose a place and tap **Start Here**.

Turn off cellular data first when away from Wi-Fi. Check that your local VPN is connected, tap **Start Here**, then turn cellular data back on once connected.

Already have LocalDevVPN? Keep using it. Apple has taken it out of the App Store, so new people need Clash Mi.

Opening AnyWhere.ipa on the iPhone itself does nothing. iPhones only open apps signed with an Apple ID, so a computer has to put it there.

<details>
<summary>Without signing in to AnyWhere, or from Windows and Linux</summary>

1. Download [AnyWhere.ipa](https://github.com/svaka2000/anywhere-app/releases/download/v2.8.1/AnyWhere.ipa) on the computer.
2. Install the newest [iloader](https://iloader.app). On Windows, install iTunes too.
3. Plug in the iPhone, sign in to iloader with your Apple ID, click your iPhone, then **Import IPA** and choose AnyWhere.ipa.
4. On the iPhone, open **Settings ▸ General ▸ VPN & Device Management**, tap your Apple ID and tap **Trust**.
5. Turn on Developer Mode, if it isn't on yet.
6. Open AnyWhere and tap **Set Up This iPhone**. With a Mac, tap **Get from My Mac**. Without one, tap **Pair Here**, which needs iOS 27.
7. Set up Clash Mi with **Get Clash Mi**, **Add the Profile** and **Connect**, as in steps 4 to 6 above.
8. Load Apple's developer support, with the iPhone plugged in and unlocked. On a Mac, open **File ▸ Set Up AnyWhere on iPhone…** and it loads by itself. On Windows or Linux, run `pip install pymobiledevice3`, then `pymobiledevice3 mounter auto-mount`.
9. Back in AnyWhere, choose a place and tap **Start Here**.

</details>

**After the iPhone restarts**, unlock it on the same Wi-Fi as the Mac. The iPhone drops Apple's developer support when it restarts, and a Mac that renews AnyWhere loads it again by itself. With AnyWhere open on the Mac that usually takes a minute or two, otherwise 15 minutes or more, and the iPhone has to be unlocked at that moment. Plugging it in hurries it. If this Mac doesn't renew it: plug the iPhone in and open **File ▸ Set Up AnyWhere on iPhone…** once.

**The 7 days:** an app signed with a free Apple ID opens for 7 days. Your Mac renews AnyWhere before that, over Wi-Fi, even with the Mac app closed. The Mac has to be on and on the same Wi-Fi as the iPhone now and then. Did you set up AnyWhere with an older version? Plug the iPhone in once and turn it on in **Settings ▸ Renewal** in the Mac app. If AnyWhere did stop opening, open the same window, click **AnyWhere stopped opening? Install it again…**, then **Install**. Your setup stays.

**Stuck?** Click **Stuck? Copy a Report** in that window, or tap **Me ▸ Not Working? Send a Report** in AnyWhere on the iPhone, and send it to us.

**An error on the way?** [These are the common ones and what to do](https://github.com/svaka2000/anywhere-app#if-something-goes-wrong).

**Updating?** The Mac app offers the update by itself. For the iPhone, choose **File ▸ Set Up AnyWhere on iPhone…** again.

## If something goes wrong

### Putting AnyWhere on the iPhone

| What you see | What to do |
|---|---|
| The guide can't sign in or install | Click **Stuck? Copy a Report** at the bottom of the window and send it to us (your Apple ID is taken out). Meanwhile, **Use iloader…** in the same step does it with a separate tool. |
| You sent a **pairing file** to the iPhone and it opens as a blank page | That file is a key for the app, not the app. Put AnyWhere on the iPhone first. The key goes in with it. |
| Your Mac asks to let **anywhere-install** use your Keychain | That's the part of AnyWhere that signs the app, reading what it saved last time. Enter your Mac's password and click **Always Allow**. |
| In iloader, sign-in fails with **503** or **-22410** | Update iloader (2.4.3 or newer), click **Settings ▸ Reset Anisette State**, and sign in again. |
| **0xe8008024** or **0xe8008018** | Apple is refusing that Apple ID, not AnyWhere. A different Apple ID may work. |
| It says you've reached the maximum number of apps | A free Apple ID allows 3 of these apps on an iPhone. Delete one and try again. |
| **Untrusted Developer** when you open it | On the iPhone, open **Settings ▸ General ▸ VPN & Device Management**, tap your Apple ID and tap **Trust**. |
| It asks for Developer Mode when you open it | Turn on **Settings ▸ Privacy & Security ▸ Developer Mode**. The iPhone restarts. Unlock it and tap **Turn On**. |
| iloader can't find the iPhone | Unlock it, use a cable that carries data, and tap **Trust**. |
| It won't install on an older iPhone | The iPhone app needs iOS 17 or newer. |

### Using it on the iPhone alone

| What you see | What to do |
|---|---|
| Clash Mi is on, but AnyWhere keeps looking for the connection | In AnyWhere, tap **Me ▸ This iPhone**, then **Add Profile Again**, and save it with **✓** in Clash Mi. If you have other profiles there, choose the one called AnyWhere. |
| **Apple's developer support isn't loaded** when you tap Start Here | The iPhone restarted, or it was never loaded. Plug it into the Mac, unlock it and open **File ▸ Set Up AnyWhere on iPhone…**. |
| Anything else | In AnyWhere, tap **Me ▸ Not Working? Send a Report** and send it to us. |

### On the Mac

| What you see | What to do |
|---|---|
| "Connect your iPhone", but it's plugged in | Unlock the iPhone and tap **Trust**. Try another cable, since some only charge, and plug straight into the Mac. Still nothing? Restart both. |
| There's no Developer Mode in the iPhone's Settings | Keep the iPhone plugged in and unlocked. Click **Show the Switch** in AnyWhere's checklist, then look in **Settings ▸ Privacy & Security** again. |
| It asks to install a helper tool | Click **Install**. It takes about a minute and needs the internet. |
| "Couldn't load Apple's developer support" | Make sure the Mac is online and the iPhone is unlocked. AnyWhere keeps trying. |
| The location didn't change | Wait until the status under the map says **Live** or **Moving**, then look in **Maps** on the iPhone. Some apps remember the old place: close the app fully and open it again. |
| The iPhone stays at the other place | Open AnyWhere and click **Stop**, or restart the iPhone. Restarting always brings the real location back. |
| Anything else | Choose **Help ▸ Copy Diagnostics** and send it to us. Your iPhone's ID, your Apple ID and your user name are left out. |

## Copies of AnyWhere

Real downloads come only from this page and [getanywhereapp.com](https://getanywhereapp.com). Anywhere else, the file may have been changed, so don't install it. Seen a copy? Please tell us at getanywhereapp@gmail.com.

© 2026–2027 the makers of AnyWhere, for the parts we made. You're welcome to download and use AnyWhere and to link here. Please don't re-upload it, sell it or put it out under another name. Parts made by others keep their own licenses.
