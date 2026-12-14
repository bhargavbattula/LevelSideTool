# xPane (LevelSideTools)

xPane is a developer toolbox for Dynamics 365 / Dataverse model-driven apps. It opens as a side pane
next to record forms.

## 1. Install the solution

1. Download the latest managed solution zip from this repo, e.g. `LevelSideTools_1_0_0_11_managed.zip`.
2. Go to [make.powerapps.com](https://make.powerapps.com) → your environment → **Solutions** → **Import solution**,
   pick the zip and finish the import.
3. Publish all customizations if the import doesn't do it for you.

## 2. Enable xPane for users (required)

After import **nobody sees the pane yet**. xPane only shows for users whose
**ShowxPane Tool** (`bbr_showxpanetool`) column on their User record is **Yes**.
New installs leave it empty for everyone.

Use [`scripts/enable-xpane-for-users-with-roles.js`](scripts/enable-xpane-for-users-with-roles.js) to turn it on
for every user who has at least one security role:

1. Open the environment in your browser (any page of a model-driven app), signed in as a
   **System Administrator** (or someone who can update User records).
2. Press **F12** → **Console**, paste the whole script, press **Enter**.
3. The first run is a **dry run**: it only lists the users it would update.
4. If the list looks right, change `DRY_RUN = true` to `DRY_RUN = false` at the top of the script,
   paste it again and confirm the prompt.
5. Users see the pane after they reload the page.

Options at the top of the script:

| Setting | Default | Meaning |
|---|---|---|
| `DRY_RUN` | `true` | Only list users; set `false` to update |
| `ONLY_ENABLED_USERS` | `true` | Skip disabled users |
| `SKIP_APPLICATION_USERS` | `true` | Skip application / service principal users |
| `INCLUDE_TEAM_ROLES` | `false` | Also include users who get a role only through a team |

The script only changes `bbr_showxpanetool`, only for users not already set to Yes, and only in the
environment open in that browser tab.

### Enable or disable a single user

In the browser console on the environment:

```js
// replace the GUID with the user's systemuserid; use false to hide xPane again
Xrm.WebApi.updateRecord("systemuser", "00000000-0000-0000-0000-000000000000", { bbr_showxpanetool: true });
```

## 3. Using xPane

Open any record's **main form** (e.g. an Account). After a second or two the xPane icon appears on the
**right edge** of the app (the pane starts collapsed). Click it to open the tools.
It does not load on dashboards or list views.

## Troubleshooting

- **No pane:** check the flag for your user in the console:
  ```js
  Xrm.WebApi.retrieveRecord("systemuser", Xrm.Utility.getGlobalContext().userSettings.userId.replace(/[{}]/g, ""), "?$select=bbr_showxpanetool").then(u => console.log(u.bbr_showxpanetool));
  ```
  It must print `true`. Then hard-reload (Ctrl+F5) on a record form.
- **"xPane is not enabled for your user"** inside the pane: the flag is not Yes for you.
- **Import fails on an environment that has the unmanaged LevelSideTools solution:** a managed solution
  can't be imported over the unmanaged one; remove the unmanaged solution first or keep using unmanaged there.
