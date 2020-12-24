# Overview
New websites shall be created using Forestry.io and our Davsk theme.
## Options
* Netlify makes for a simple deployment with subdomains pointing to specific branches of the repo.
* Cloudflare DNS provides specific tools for monetization which are desirable in the future but deployment is a bit more complex.
* Netlify DNS and Cloudflare DNS are not compatible, we must use one or the other but not both on the same project.
* Node is useful for maintaining the Dart version of SASS as we are using SMACSS compliant SCSS code to create our CSS. However, the Node config is at the project level and not at the website level so all style changes must be compiled, committed, and pushed manually as our Hugo build process shall not be recompiling the SCSS.
# Prerequisites
* Repo account on GitHub.com or GitLab.com
* Netlify account
* Forestry.io account

