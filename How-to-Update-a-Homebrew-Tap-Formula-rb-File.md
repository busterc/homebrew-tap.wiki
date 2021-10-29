
Inside the `<formula>.rb` file (eg. `osx-iso.rb`):
1. Replace `url` with a link to the new `*.tar.gz` location
2. Replace `sha256` with the result of `curl -Ls <url> | shasum -a 256`
3. Commit `<formula>.rb`
4. Tag the repo with `gtagdate`
