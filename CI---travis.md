Our overwhelming objective for CD was to create a repeatable, safe way to deliver software to production as quickly as possible while ensuring confidence and stability.

Starts with  --language - the language the code is build upon
env - Variables used during install/script
       Environment variables that are global in to the matrix
read more [here](https://docs.travis-ci.com/user/environment-variables/) - 
EXAMPLE:
env:
  global:
    - CAMPFIRE_TOKEN=abc123
    - TIMEOUT=1000
secure - Encrypted sentitive data(API creds
env:
  global:
    - secure: mcUCykGm4bUZ3CaW6AxrIMFzuAYjA98

Environemnt variables can be set in Settings as wel


https://github.com/TransactCharlie/cpu-trainer/blob/master/.travis.yml
Travis is hosted , distributed continuous delivery service
    OPTIONAL Install apt addons
    OPTIONAL Install cache components
    before_install
    install(Consists of  many python packages needed to run the code mentioned in the script)
    before_script
    script
    OPTIONAL before_cache (for cleaning up cache)
    after_success or after_failure
    OPTIONAL before_deploy
    OPTIONAL deploy
    OPTIONAL after_deploy
    after_script

Example


reference:
https://github.com/softwaresaved/build_and_test_examples/blob/master/travis/HelloWorld.md
https://docs.travis-ci.com/user/for-beginners/