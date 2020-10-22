# Docker Based Setup

https://github.com/EFForg/https-everywhere-full-fetch-test

## Recent Tests
* [April 2020](https://github.com/EFForg/https-everywhere/issues/18866)
* [December 2017](https://github.com/EFForg/https-everywhere/issues/13829)

## Before Each Run
- [ ] Update the cipher list in https://github.com/EFForg/https-everywhere/blob/c7da7b7eb704a697cc3d44e406c1912e45b954a9/test/rules/src/https_everywhere_checker/http_client.py#L48-L49 with ciphers from an updated version of Firefox ESR (https://github.com/EFForg/https-everywhere/pull/18964)

- [ ] Create an issue (or send an email) announcing that there will be a forthcoming run of the full fetch test

- [ ] Update certificate bundle: 

      https://github.com/EFForg/https-everywhere/blob/master/utils/create-platform-certs/README.md

- [ ] Update User agent in `http.checker.config`

      Example: https://github.com/EFForg/https-everywhere/pull/19004