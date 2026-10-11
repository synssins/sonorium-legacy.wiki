# Sign-in and Users

> **Coming in the next release.** Sign-in, users, keys and Link App are not in the current release yet.

Sonorium can ask who is using it. Think of it as a building with a front door: the **Users** plugin hands keycards to the people who live there, and the **Integration** plugin cuts spare keys that open only some rooms, for devices and programs. Both plugins come with Sonorium and start switched on (see [Plugins](Plugins)).

Sign-in covers the web UI and the API. Speakers never need to sign in: anyone on your network can listen to a channel that is playing, but can't change anything.

---

## Signing in for the first time

### A new install

The first visit shows **Create the admin account**. Sign-in is on from the start.

![Create the admin account](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/signin-first.png)

Type a username, a password, and the password again, then click **Create account**. This account is an **Admin**: it can change every setting and add more people later.

### An update from an older version

Nothing changes after the update: Sonorium stays open to anyone on your network, as before. A banner at the top of every page says **Sign-in is off**, with a button for the next step:

1. **Create the admin account**, as above.
2. **Require login**: from then on, the web UI and the API need a sign-in, a linked phone or a key.

The banner can be hidden with its **×**.

### The Home Assistant app

Home Assistant's sidebar opens Sonorium without a second sign-in: Home Assistant already signed you in, and your Home Assistant user gets a Sonorium account as an Admin.

Sonorium's direct ports (8008, and 8808 for HTTPS) stay open on your network until you choose otherwise. To protect it:

1. In Sonorium, open **Settings → Users & devices** and give your account a password (**⋯ → Reset password…**). You'll use it when you open Sonorium on its port instead of through Home Assistant.
2. Click **Require login** in the banner at the top.

To keep the web UI in Home Assistant's sidebar only, set `web_ui_only_through_ha` to `true` on the add-on's **Configuration** tab. Ports 8008 and 8808 then serve only streams, linked phones and keys.

---

## Signing in and out

![The sign-in screen](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/signin-forgot.png)

A browser stays signed in for 30 days, or until it hasn't been used for 14 days. After five wrong passwords in a minute from one address, Sonorium waits before it accepts another try.

The person signed in is shown at the bottom of the menu on the left.

![The signed-in user](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/sidebar-user.png)

- **A:** the username and role.
- **B: Sign out:** signs this browser out.

### Forgotten password

**1:** On the sign-in screen, click **Forgot password?** (**1** above).

![Sign in with a code](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/signin-code.png)

The **Sign in with a code** screen asks for a six-digit code from a phone that is linked to your account (see [Link App](#link-app)). The code works once, for 5 minutes. After it, Sonorium asks for a new password. Your other browsers are signed out; linked phones stay linked.

Without a linked phone, use the recovery switch:

- **Docker:** set `BYPASS_LOGIN=true` in the `environment:` part of your compose file, and run `docker compose up -d` again.
- **Home Assistant app:** set `bypass_login` to `true` on the add-on's **Configuration** tab, and restart the add-on.

While it is on, the web UI needs no sign-in and every page shows a warning. Open **Settings → Users & devices**, reset your password, then set the switch back to `false` and restart Sonorium the same way. Linked phones and keys keep working throughout.

---

## Roles

Every account has one of two roles.

| | Admin | User |
|---|---|---|
| Channels: play and stop, change theme, preset, volume and speakers, add and remove | Yes | Yes |
| Playlists and sequences: run and edit | Yes | Yes |
| Themes and presets | See, edit, upload and delete | See |
| Speakers | Everything | See, mute and volume |
| Settings, plugins, Users & devices, Keys | Yes | No: hidden in the menu |
| Link their own phone | Yes | Yes |

Sonorium always keeps at least one Admin.

---

## Users & devices

**Settings → Users & devices** lists the people who can sign in, and the browsers and phones each one uses. Only an Admin sees it.

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/users-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Users & devices**.

![The Users & devices page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/users-page.png)

- **A: Arrow:** shows or hides the user's browsers and phones. Your list is open when the page opens.
- **B: Role:** **Admin** or **User**.
- **C: Devices:** how many browsers and phones are signed in.
- **D: Last seen:** when the user last used Sonorium.
- **E: ⋯:** more options for the user (below).
- **F: Remove:** signs that browser out, or unlinks that phone. You confirm first.
- **G: Sign out:** shown on the browser you're using (**This browser**): signs it out.
- **H: Add user:** makes a new account.

### The user's ⋯ menu

![The user's menu](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/users-menu.png)

**1:** Click **⋯** on the user's row.

- **A: Make Admin** (or **Make User**): changes the role. The last Admin can't be made a User.
- **B: Reset password…:** sets a new password. The user's browsers are signed out; linked phones stay linked.
- **C: Sign out of every device:** signs out every browser and unlinks every phone of the user. You confirm first.
- **D: Remove user…:** removes the account and signs out its devices. You confirm first. You can't remove your own account.

### How to add a user

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Users & devices** (see the first screenshot in this section).

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/users-add-1.png)

**3:** Click **Add user** in the top right. The **Add user** window opens.

![Steps 4 to 8](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/users-add-2.png)

**4:** Type a username.

**5:** Type a password.

**6:** Type the password again.

**7:** Pick a **Role**: **User** or **Admin** (see [Roles](#roles)).

**8:** Click **Add user**.

Give the person their username and password; they can sign in straight away.

---

## Keys

A key lets a device, a program or a person use Sonorium without signing in: an ESP32 button, a Node-RED flow, a script. Unlike an account, a key allows only the items checked on it, like a spare key that opens only the garage. Keys are made on **Settings → Keys**, by an Admin.

### How to make a key

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/keys-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Keys**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/keys-new-1.png)

**3:** Click **New key** in the top right. The **New key** window opens.

![Steps 4 to 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/keys-new-2.png)

**4:** Type a name that says where the key is used, for example "Kitchen button".

**5:** Pick when the key stops working: in 7, 30 or 90 days, in 1 year, or **Never**.

**6:** Check what the key may do. In this example, a button that calls a plugin's webhook trigger needs **Run triggers** only.

**7:** Click **Make key**. The **Key issued** window opens.

![Steps 8 and 9](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/keys-issued.png)

**8:** Click **Copy** and paste the key where the device or program needs it.

**9:** Click **Done**.

The key is shown only once. Sonorium keeps a fingerprint of it, not the key, so it can't show it again. If it is lost, revoke it and make a new one.

### What a key can be allowed

| Area | Items |
|---|---|
| **Channels** | View · Play and stop · Change theme, preset and volume · Change speakers · Add and remove. **All channels** or **Only these…** limits the key to some channels. |
| **Themes and presets** | View · Edit · Upload and delete |
| **Playlists and sequences** | View · Run · Edit |
| **Speakers** | View · Mute and volume · Change settings |
| **Triggers** | Run triggers |
| **Events** | Read events |
| **Plugins** | Use plugin pages and buttons |
| **Settings** | View · Change |

A key never manages users or keys.

### The Keys page

![The Keys page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/keys-page.png)

- **A: Allowed:** what the key may do.
- **B: Expires:** the day the key stops working. A key that never expires is marked with a warning sign.
- **C: ⋯:** **Edit…** changes the name, the expiry and the checked items, from the key's next use. **Revoke…** stops the key at once; you confirm first.

**Last used** shows when the key was last used.

### Using a key

Send the key with each request, in one of these headers:

```
Authorization: Bearer sk_...
X-Sonorium-Token: sk_...
```

For example, to stop every channel from a script, with a key that is allowed **Play and stop** under **Channels**:

```sh
curl -X POST -H "Authorization: Bearer sk_..." http://sonorium.local:8008/api/sessions/stop-all
```

---

## Link App

**Link App** links a phone to your account with a QR code, so the phone can control Sonorium without a password. The button is at the top right of the **Channels** page, on a screen as wide as a computer's.

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/linkapp-1.png)

**1:** On the **Channels** page, click **Link App**. The **Link App** window opens.

![The Link App window](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/linkapp-2.png)

- **A: QR code:** an ordinary web address (`https://sonorium.app/link#...`) that any camera app can read. Everything after the `#` stays on the phone: it holds Sonorium's addresses on your network, a one-time code, and a fingerprint of Sonorium's certificate, so the phone can check it is talking to your Sonorium before it sends anything.
- **B:** the account the phone will act as.
- **C:** the code works once, and expires after 5 minutes. The countdown shows the time left.
- **D:** four words made from Sonorium's certificate. A phone that signs in with a username and password instead of the QR code shows the same four words; if they match, it is talking to your Sonorium.
- **E: New code:** makes a new code; the old one stops working.
- **F: Done:** closes the window.

A linked phone shows up under **Settings → Users & devices**, in its user's list, where **Remove** unlinks it. A linked phone can do what its user may do, except manage users, devices and keys.

---

## Addresses and ports

| Port | What it serves |
|---|---|
| **8008** | The web UI, the API and the audio streams, over HTTP. Speakers use this port. |
| **8808** | The web UI and the API over HTTPS, used by linked phones. The certificate is made by Sonorium itself, so a browser warns about it the first time; the phone checks the certificate's fingerprint instead. |

In Docker, `SONORIUM_HTTPS_PORT` changes the HTTPS port. In the Home Assistant app, change the port mapping on the add-on's **Network** tab.

**sonorium.local:** the Docker version (with `network_mode: host`) announces itself on your network, so a browser can open `http://sonorium.local:8008`. If another device already uses that name, Sonorium takes `sonorium-2.local` (then `-3`, and so on); the log says which name it got. The Home Assistant app doesn't announce itself; use the Home Assistant machine's address.

The full technical description is in [docs/AUTH.md](https://github.com/synssins/sonorium/blob/main/docs/AUTH.md).
