## Branch Listing

| Branch Name | Description |
| ---- | ---- |
| `jsx-fragment-syntax` | My original attempt to implement fragment syntax based off of branch `6.x`. Doesn't follow current JSX spec. |
| `jsx-fragment-syntax-squashed` | A squashed version of `jsx-fragment-syntax` to make it easy to cherrypick |
| `jsx-fragment-syntax-6.18.2` | Branch off tag `v6.18.2` for FB compatibility. It includes some changes over the cherrypicked commit from `jsx-fragment-syntax-squashed`. Doesn't follow current JSX spec. |
| `jsx-fragment-syntax-6.18.2-2`* | Branch off tag `v6.18.2` re-written from scratch, following current JSX spec. |
| `add-jsx-fragment-syntax`* | Branch off Babel-master re-written from scratch, following current JSX spec, for open source. |
| `jsx-fragment-syntax-6.7` | Branch off OS Babel 6.7.7 |
| `jsx-do-generator-expression-6.18`* | Branch off `jsx-fragment-syntax-6.18.2-2` (facebook's custom branch) for new JSX do generator expressions |
| `www-master`* | Source of truth for www's Babylon. |
| `jsx-do-generator-expression-6.18`* | Branches off `www-master`, adding support for generator expressions in JSX .|
| `general-gexp-6.18`* | Branches off `jsx-do-generator-expression-6.18`, but also adds support for general generator expressions. |