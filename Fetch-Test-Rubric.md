## Docker Based Setup

https://github.com/EFForg/https-everywhere-full-fetch-test

`git clone https://github.com/EFForg/https-everywhere-full-fetch-test.git`

`sudo docker build -t httpse-fetch .`

To log into container while process is running:
  `docker exec -it <containerid> /bin/bash`

## Recent Tests
* [April 2020](https://github.com/EFForg/https-everywhere/issues/18866)
* [December 2017](https://github.com/EFForg/https-everywhere/issues/13829)

## Before Each Run
- [ ] Update the cipher list in https://github.com/EFForg/https-everywhere/blob/c7da7b7eb704a697cc3d44e406c1912e45b954a9/test/rules/src/https_everywhere_checker/http_client.py#L48-L49 with ciphers from an updated version of Firefox ESR (https://github.com/EFForg/https-everywhere/pull/18964)

- [ ] Create an issue (or send an email) announcing that there will be a forthcoming run of the full fetch test

- [ ] Update certificate bundle: 

      https://github.com/EFForg/https-everywhere/blob/master/utils/create-platform-certs/README.md

- [ ] Update Tor Browser User agent in `http.checker.config`

      Example: https://github.com/EFForg/https-everywhere/pull/19004
- [ ] Make sure [Allowlist](https://github.com/EFForg/https-everywhere/blob/master/utils/ruleset-allowlist.csv) is up to date and accounts for [onions](https://blog.torproject.org/cooking-onions-names-your-onions) especially

## After Test Processing
- `git checkout -b patch`

- `git format-patch master --stdout > /patch/diff.patch`

Use SplitPatch to parse each patch individually if needed
https://github.com/benjsc/splitpatch
`sudo apt-get install splitpatch`

1. `scp` Patch File from server
2. Apply patch file to patch branch locally

  `git apply --check patch`

  `git apply patch`

3. Amend test coverage and lingering ruleset reference