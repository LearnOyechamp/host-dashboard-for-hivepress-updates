# Host Dashboard for HivePress: Support Guide

Thanks for buying **Host Dashboard for HivePress**. This guide covers installing,
setting up, updating and fixing common problems.

**Contents:** [Requirements](#requirements) · [Install](#install) ·
[Set it up](#set-it-up-in-10-minutes) · [What your users see](#what-your-users-see) ·
[Settings](#settings-reference) · [Updating](#updating-free-for-life) ·
[Troubleshooting](#troubleshooting) · [Getting help](#getting-help) ·
[For developers](#for-developers)

---

## Requirements

- WordPress 6.0 or newer, PHP 7.4 or newer
- [HivePress](https://wordpress.org/plugins/hivepress/) (free), with any HivePress theme
- Optional HivePress extensions: **Bookings, Messages, Reviews, Favorites, Memberships**.
  Their sections appear on their own when the extension is active.
- Optional: **Notifications for HivePress**, for the notifications panel (version 2.8.0 and newer).

## Install

1. Download `host-dashboard-for-hivepress-X.Y.Z.zip` from your
   [Gumroad library](https://app.gumroad.com/library). Don't unzip it.
2. In WordPress go to **Plugins → Add New → Upload Plugin**, choose the zip and
   click **Install Now**, then **Activate**.
3. Go to **Settings → Host Dashboard**.

That's it. Log in as a host and open your account page (usually `/account/`) to
see the new dashboard.

> The plugin doesn't change your HivePress data or templates. If you deactivate
> it, your account pages look exactly as they did before.

## Set it up in 10 minutes

All of this is in **Settings → Host Dashboard**.

1. **Wording.** Tell it what your listings are called, for example *homestay /
   homestays*, *venue / venues*. Set the role label (*Host*, *Vendor*, *Provider*)
   and the main button (for example *+ Add homestay*).
2. **Look.** Add your logo, or leave it empty to use your site logo, and pick
   colours for the sidebar, buttons, accent and welcome banner.
3. **Sections.** Untick anything you don't want: welcome banner, plan strip,
   number tiles, upcoming bookings, quick actions, bell, redesigned Bookings or
   Memberships pages, the booking details drawer and the notifications panel.
4. **Guests.** Choose what people who only book (not host) see: their guest
   home, recommendations, travel guides from your blog, trip alerts and a
   "Become a host" link.
5. **Onboarding.** Keep **Guide new hosts step by step** on to walk new hosts
   through their profile, first listing and going live.
6. Click **Save Changes**, then open your account area to check it.

**Tip:** use **Preview onboarding as me**, at the bottom of the settings page,
to see what a brand-new host sees. It only affects your own account.

## What your users see

### Hosts

- **Dashboard** (`/account/dashboard/`): welcome banner with a setup score and
  their "next best move", their plan, number tiles (listings, pending,
  upcoming, bookings, rating, saves), upcoming bookings and quick actions.
- **Bookings:** tiles and tabs for *Requests / Upcoming / Past / Canceled /
  All*, plus search. Hosts who also travel can switch between *On my listings*
  and *My trips*.
- **Booking details drawer:** clicking a booking opens a panel from the right with:
  - the dates, number of nights, guest, price, extras, notes and a timeline;
  - **Accept**, **Decline** (with a reason for the guest), **Cancel** or
    **Unblock dates**;
  - **Messages** with the guest, including quick replies.

  It all goes through HivePress, so HivePress still sends its usual emails.
  Ctrl/Cmd-click a booking to open the classic page instead.
- **Memberships:** current plan, usage, all plans side by side with
  *Recommended* tags and *Upgrade* buttons, and billing history.
- **Notification bell:** new booking requests, guests arriving in the next two
  days, listings waiting for approval, plans about to end, new reviews and saves.
- **Notifications panel** (from version 2.8.0, with Notifications for HivePress):
  **See all** in the bell, any notification in the bell, or **Notifications** in
  the menu opens a panel from the right instead of a new page.
  - **The list** shows every notification with its type and time, plus
    *All / Unread* tabs, **Mark all as read** and **Load more**.
  - **Click a notification** to see it in full:
    - **a booking:** the booking itself, with Accept / Decline and messages;
    - **a message:** the conversation, with a reply box;
    - **a review or listing:** the listing.
  - Opening a notification marks it read. You can also **mark it unread** or
    **delete** it, and **Back** returns to the list.
  - Guests get the same panel for their own notifications.

### Guests (people who book)

- Their own home page: saved listings, upcoming trips, recommendations, travel
  ideas and trip alerts (new listings in a place they follow, price drops on
  saved listings).
- Host menus, plans and the "Add listing" button stay hidden.

### Who counts as a host?

Someone becomes a host when **you approve (publish) their first listing**, the
same rule HivePress uses for vendors. Before that they see "Hosting: under
review". You can see everyone's status in the **Host status** column on
**Users**.

## Settings reference

| Section | What it controls |
|---|---|
| **Wording** | Name for listings (singular/plural), role label, main button text and link, note above plans, text after prices (e.g. "/ night"), daily tips in the welcome banner (one per line) |
| **Look** | Logo, sidebar, accent, button, banner and background colours |
| **Sections** | Dashboard page, welcome banner, plan strip, tiles, upcoming bookings, quick actions, "View site" button, main button, bell, Bookings page, booking drawer, notifications drawer, Memberships page, dashboard on plan checkout pages |
| **Guests** | Guest label, guest home, recommendations, experiences category, travel guides (and their category), trip alerts, "Become a host" link |
| **Onboarding journey** | Step-by-step guide for new hosts, and whether to ask new users if they want to host or only book |
| **Notifications** | Address of a notifications add-on, if you use one, so its unread count appears in the bell |

Membership plan cards use each plan's description from **Memberships → Plans**:
the first paragraph becomes the tagline and each bullet point becomes a feature
with a tick.

## Updating (free for life)

Every new version is free for you, forever.

**How you'll know:** your **Plugins** screen shows *"There is a new version of
Host Dashboard for HivePress available"*. **Settings → Host Dashboard** shows it
too. Gumroad may also email you.

**How to update:**

1. Download the new zip from your [Gumroad library](https://app.gumroad.com/library).
2. Go to **Plugins → Add New → Upload Plugin**, choose the zip, click **Install Now**.
3. Click **Replace current with uploaded**.

Your settings are kept. WordPress's "Enable auto-updates" doesn't apply to this
plugin, because new versions come from your Gumroad library.

To check right away, click **Check for updates** under the plugin on the
Plugins screen. Sites check on their own about every 12 hours.

**What changed in each version:** click **View version details** in the update
notice, or see [update.json](update.json).

## Troubleshooting

**Try these first:** update to the latest version, then clear any caching
plugin or host cache (and your browser cache), then reload.

<details>
<summary><b>The dashboard doesn't appear</b></summary>

- You must be **logged in**. The dashboard only shows on HivePress account
  pages (`/account/…`).
- Check that HivePress is active and the plugin is activated.
- If `/account/` opens a different page, make sure **Settings → Host Dashboard
  → Sections → Dashboard page** is ticked.
</details>

<details>
<summary><b>The sidebar menu is empty or missing items</b></summary>

HivePress hides account pages that have nothing in them yet. For example,
**Bookings** appears once there is a booking. Guests never see host-only items
like Listings, Calendar and Memberships.
</details>

<details>
<summary><b>I'm a new host but don't see host menus</b></summary>

Host menus appear once an admin **approves (publishes) your first listing**.
Until then you'll see "Hosting: under review".
</details>

<details>
<summary><b>The booking drawer shows "This booking couldn't be loaded"</b></summary>

- Reload the page. If you were logged out, log back in.
- Click **Open the full page** in the drawer to use the classic HivePress page.
- If it keeps happening, turn off **Sections → Booking details drawer** and
  [contact us](#getting-help).
</details>

<details>
<summary><b>Accept, Decline or Send message gives an error</b></summary>

The message comes from HivePress itself. For example, you can't message
yourself, and a listing must be published before messages can mention it.
Read the message in red, and if it isn't clear, [contact us](#getting-help)
with a screenshot.
</details>

<details>
<summary><b>"See all" or Notifications opens a page instead of the panel</b></summary>

- The panel needs version 2.8.0 or newer and the **Notifications for HivePress**
  plugin. Check your version at the top of **Settings → Host Dashboard**.
- Make sure **Sections → Notifications drawer** is ticked.
- Ctrl/Cmd-click always opens the normal page. That's on purpose.
- Clear your caching plugin and browser cache after updating.
</details>

<details>
<summary><b>A notification opens but shows only its text</b></summary>

The panel shows the booking, conversation or listing when the notification
links to one. Others, like orders or account emails, show their text and an
**Open** button that goes to the right page. If a booking isn't yours, for
example after a listing changed owner, only the text is shown.
</details>

<details>
<summary><b>Colours or layout look wrong after an update</b></summary>

Your cache is still serving the old styles. Clear your caching plugin, CDN and
browser cache.
</details>

<details>
<summary><b>Uploading the new version adds a second copy instead of replacing it</b></summary>

WordPress recognises a plugin by its folder, which must be called
`host-dashboard-for-hivepress`. Always upload the zip from your Gumroad library,
and don't unzip and re-zip it.

From version 2.8.0 the plugin fixes a wrongly named folder by itself during the
upload, and warns you on the Plugins screen if there are two copies.

If you already have two copies:
1. **Deactivate** the extra copy on the **Plugins** screen and **Delete** it.
   On 2.8.0 and newer your settings are kept while one copy stays installed.
2. If you're on an older version, remove the extra folder with your hosting
   **File Manager** instead. Deleting it from the Plugins screen would also
   delete your settings.
3. If the only copy is in a folder with another name (like
   `host-dashboard-for-hivepress-main`), rename that folder to
   `host-dashboard-for-hivepress` in your File Manager, then **Activate** the
   plugin again. Your settings are kept.
</details>

<details>
<summary><b>"Automatic update is unavailable for this plugin"</b></summary>

That's expected. Download the new version from your
[Gumroad library](https://app.gumroad.com/library) and upload it as described
in [Updating](#updating-free-for-life).
</details>

<details>
<summary><b>Something conflicts with my theme or another plugin</b></summary>

Deactivate Host Dashboard for HivePress. Your site goes straight back to your
theme's design and no data is lost. Then [contact us](#getting-help) with the
theme and plugin names.
</details>

## Getting help

Reply to your **Gumroad receipt email**, or message us from the
[product page](https://902164889637.gumroad.com/l/hivepress-host-dashboard).
Please include:

1. Your plugin version (**Plugins** screen, or the top of **Settings → Host
   Dashboard**)
2. Your WordPress, HivePress and theme versions
3. What you did, what you expected and what happened
4. A screenshot, if you can

## For developers

All hooks are prefixed `hdh_`.

- **Filters:** `hdh_is_host`, `hdh_is_applicant`, `hdh_host_only_menu_items`,
  `hdh_host_only_routes`, `hdh_guard_host_pages`, `hdh_redirect_account_root`,
  `hdh_account_base`, `hdh_urls`, `hdh_templates`, `hdh_settings`, `hdh_stats`, `hdh_bookings`,
  `hdh_booking_url`, `hdh_plan_url`, `hdh_alerts`, `hdh_guest_alerts`,
  `hdh_alert_send_email`, `hdh_destination_taxonomy`, `hdh_search_town_field`,
  `hdh_update_manifest_url`
- **Action:** `hdh_became_host` (runs when a user's first listing is approved)

Example: call listings "rooms" for one specific site.

```php
add_filter( 'hdh_settings', function ( $settings ) {
	$settings['noun_singular'] = 'room';
	$settings['noun_plural']   = 'rooms';
	return $settings;
} );
```

---

*This repository only holds this guide and `update.json`, the file your
WordPress site reads to learn about new versions. The plugin itself is
available to buyers from Gumroad.*
