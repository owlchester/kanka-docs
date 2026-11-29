# Import

Campaign admins can import data into a campaign from `Settings > Import`. Kanka supports three kinds of imports on this page: CSV files for bulk creating entries, a `.zip` file containing markdown files (from Obsidian or Notion), and full campaign `.zip` exports for duplicating worlds or restoring backups.

All imports run in the background and may take a few minutes depending on file size. You and any other campaign admins will receive a notification when the import finishes. Import history older than 90 days is automatically deleted.

## CSV and Markdown import

As of **Kanka 4.1**, CSV and Markdown importing is free for all campaign admins and supports `.csv` and `.zip` files up to **50 MiB**. It lets you create many new entries at once in a single category, including custom categories.

Your CSV file must be saved with **UTF-8** encoding and must have at least one column that is filled in for every row. After you upload the file, Kanka validates it in the background and notifies you when it is ready. Open the import from the table to choose the target category, map your CSV columns to entry fields, preview the entries, and start the import. You can also assign tags to all imported entries, and when importing characters you can map extra columns as appearance or personality traits.

Your Markdown files can be saved in multiple sub-folders, everything gets flattened upon import.

## Full campaign export (.zip)

Subscribers on the **Wyvern** and **Elemental** plans can import a `json` export `.zip` file (up to **512 MiB**) created with the [campaign export](/features/campaigns/export) feature. Keep in mind that `markdown` exports cannot be imported.

Importing a campaign export adds entries, articles, properties, galleries, maps, calendars, timelines, custom categories, and other linked data into the target campaign. Large worlds can take a while to finish, so give the background job time to complete.

### Old exports not working

Campaign exports created before **Kanka 2.1** are not compatible with the importer. You can check which version created your file by opening the `.zip` archive and reading `info.md`. The `kanka_version` value shows the Kanka version used for the export. If there is no `info.md` file in the archive, the export is too old to import.

### Premium features

Premium data included in a `.zip` export is still imported into the campaign. If the target campaign is currently on the free plan, those premium features will become visible once the campaign is upgraded.

### What is not included in a campaign export

Some campaign settings and features are not part of campaign exports, so they are not imported either. The main ones currently excluded are permissions, family trees, dashboards, plugins, custom theming, bookmarks, and deprecated categories such as dice rolls and conversations.

## Can I run an import more than once?

Every import creates brand new entries rather than updating existing ones. Running the same `.csv` or `.zip` file more than once in the same campaign will create duplicate entries.