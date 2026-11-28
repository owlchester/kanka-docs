# Custom Domains

Custom domains are a new feature with **Kanka 4.1** that let you share your campaign on your own web address, such as `wiki.example.com`. Visitors can browse your world without seeing Kanka's standard marketing footer, login prompts, or ads.

## Requirements

To use a custom domain, you need an active **Elemental** subscription and you must be an admin of the campaign. The campaign must have Premium features enabled, and its visibility must be set to Public or Unlisted. Each Elemental subscriber can connect a custom domain to one campaign at a time.

## How to set up a custom domain

Open your campaign on Kanka and go to Campaign Settings, then select Custom domain. You can also open the Command Center and search for _Custom domain_.

Enter the domain you want to use, such as `wiki.example.com`. Do not include `https://`, ports, or extra paths. Submit the form to send your request to the Kanka team. Your domain status will show as pending activation.

Next, log in to your DNS provider and create a `CNAME` record that points your chosen domain to `custom.kanka.io`. Subdomains like `wiki.example.com` or `lore.example.com` work with every DNS provider. Root domains without a subdomain, like `example.com`, only work if your DNS provider supports CNAME flattening, ALIAS, or ANAME records.

Once your DNS changes propagate, visiting your domain will show a status page confirming that your DNS is pointing to Kanka's servers and that the Kanka team has not activated the domain yet. After our team activates your domain and sets up SSL, you will receive a notification in Kanka and your site will go live automatically.

## Read-only mode

For security and simplicity, custom domains are read-only. Visitors can read your public pages, browse entity lists, explore maps, and use public dashboard widgets. Visitors cannot log in, register, or edit content on your custom domain.

If you or your players want to log in or make edits, click the Open in Kanka link in the top bar to jump straight to the same page on Kanka. Because custom domains are read-only, advanced filter dialogs and subscriber-only pagination options are hidden on custom domains.

## Search engines and SEO

When your custom domain is active on a Public campaign, Kanka sets canonical tags so search engines treat your custom domain as the main address for your world. Link previews on platforms like Discord also use your campaign name as the site name. If your campaign is set to Unlisted, Kanka adds a noindex tag so search engines do not list your pages.

## Updating, removing, and grace periods

You can change your domain at any time from the Custom domain settings page. Updating the domain sets its status back to pending until our team activates the new address. Removing a custom domain disconnects it from the campaign immediately and frees your slot so you can assign it to another campaign.

If your campaign is switched to Private, your custom domain stops showing campaign content right away to protect your privacy. Making the campaign Public or Unlisted again brings the domain back online.

If your Elemental subscription ends, you downgrade to another tier, or the campaign loses Premium status, your active custom domain enters a 14-day grace period instead of going offline immediately. If you restore your Elemental subscription and Premium status before the grace period ends, your domain stays active without interruption. If eligibility is not restored in time, the domain is suspended. If you leave a campaign that uses your custom domain, the domain is automatically removed and your slot is freed.