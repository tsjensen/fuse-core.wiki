**How to use *Fuse Core* to build your own free production website**

## Prerequisites

You need:

- a GitHub account  
  This is free, just [sign up](https://github.com/join) on their website if you didn't already.
- the links to your social media profiles

No web development knowledge required! These instructions will guide you through the whole thing, until you have the
running website.

> [!TIP]
> The GitHub user ID and the "repository name" chosen later will make up your website URL. It will be
> `https://YOUR_GITHUB_USER.github.io/YOUR_REPO_NAME/`. Keep this in mind when choosing those names.

## Steps

1. Log in to GitHub and view the [Fuse Core](https://github.com/tsjensen/fuse-core) page.
1. Create a fork by pressing the **Fork** button in the top right corner. This takes a short moment, after which you
   are in your own copy of the site at `https://github.com/YOUR_GITHUB_USER/fuse-core`. From now on, everything we do
   is in this copy (fork).
1. Go to the **Settings** tab and find the **Repository name** input box. This is essentially the name of the website.
   Choose a name that consists only of lower-case letters, digits, and hyphens. Press **Rename** to activate.
1. Click on the file called *_config.yml*. Edit it by pressing the little pen icon in the top right corner.
1. Change the values of `url` and `baseurl` to match the names you chose above:

       url: https://YOUR_GITHUB_USER.github.io/YOUR_REPO_NAME/
       baseurl: '/YOUR_REPO_NAME'
1. Also change any of the other values to your liking. The `links` section is where your social media links are
   configured. Set the `show` field to `true` in order to display a link, or `false` to hide it.  
   You may add more links if you want, and you can reorder the list to change the order of links on the website.

   > *Hint:* The icons are Font Awesome icons. Choose any non-pro icon from their
   [solid](https://fontawesome.com/search?s=solid) or
   [brands](https://fontawesome.com/search?ip=brands) galleries. For example, the little
   [android robot](https://fontawesome.com/icons/android?f=brands) can be chosen by giving `fa-brands fa-android` as
   the value for the link's `icon` field. So you have `fa-brands` for brands, or `fa-solid` for solid.
1. Save your changes by pressing the green **Commit changes** button at the bottom.
1. Now go grab a coffee, as GitHub will need a few minutes to publish the site. On the *Settings* tab under
   *GitHub Pages*, there should (after a while) be a green box saying
   > ✓ Your site is published at https://YOUR_GITHUB_USER.github.io/YOUR_REPO_NAME/

That's it - congratulations! By the way, subsequent updates should be much faster and normally happen within seconds.  
It is basically possible to even use
[your own domain name](https://help.github.com/articles/using-a-custom-domain-with-github-pages/), but be warned:
It is much harder to configure than the above. All the above steps are still needed, so the custom domain is something
you can always add later.

Also, you may want to delete the `README.*` files - after all, it's your website now!
