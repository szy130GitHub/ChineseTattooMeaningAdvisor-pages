# Chinese Tattoo Meaning Advisor GitHub Pages External Link Page

This directory contains a static GitHub Pages overview page for Chinese Tattoo
Meaning Advisor.

Live product domain:

https://www.chinesetattoomeaning.com

The GitHub Pages page is intentionally static. The live advisor, tattoo checker,
theme gallery, design flow, checkout, and human review workflows remain on the
production domain above.

## Local Verification

From the main project root:

```bash
pnpm test -- tests/github-pages-static.test.ts
```

Open the local static page:

```powershell
$page = [System.Uri]::new((Resolve-Path -LiteralPath 'github-pages\index.html').Path).AbsoluteUri
Write-Output $page
```

## Publishing

Publish the contents of `github-pages/` as an independent static GitHub Pages
repository, for example:

```powershell
Set-Location github-pages
git init -b main
git add .nojekyll README.md index.html styles.css assets
git commit -m "feat: publish GitHub Pages external link page"
gh repo create szy130GitHub/ChineseTattooMeaningAdvisor-pages --public --source . --remote origin --push --description "Chinese Tattoo Meaning Advisor GitHub Pages external link page" --homepage https://www.chinesetattoomeaning.com
gh api -X POST repos/szy130GitHub/ChineseTattooMeaningAdvisor-pages/pages -f source[branch]=main -f source[path]=/
```
