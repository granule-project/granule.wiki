To install Granule you need three components: Z3, Stack, and Granule itself. 

# 1. Z3

#### MacOS

Recommended: use `homebrew`.

    brew install z3

If you don't have `brew`, first run

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Alternative: download the [precompiled binary](https://github.com/Z3Prover/z3/releases) and put it on your path, e.g., assuming the binary is located in `~/Downloads/z3/bin/`:

    mv ~/Downloads/z3/bin/z3 /usr/local/bin/z3

#### Linux and Windows

Recommended: install Z3 via your package manager of choice.

Alternative: download the [precompiled binary](https://github.com/Z3Prover/z3/releases) and put it on your path.

# 2. Stack

If you are using Mac OS X, you may be able to skip this step and use the binary release (https://github.com/granule-project/granule/releases/tag/0.7.1.0).

Stack can manage all the Haskell-related build dependencies for you automatically, with sandboxing.

#### Linux and Mac OS X

    curl -sSL https://get.haskellstack.org/ | sh


#### Windows

See https://docs.haskellstack.org/en/stable/install_and_upgrade/

# 3. Granule

### Mac OS X binary

There is a release binary for v0.7.1.0 here: https://github.com/granule-project/granule/releases/tag/0.7.1.0

### From source

To build the Granule frontend `gr` and the interactive mode `grin` just run:

    git clone https://github.com/granule-project/granule && cd granule && stack setup && stack install --test

If all tests do not pass, please open an issue with details.

# Troubleshooting

If you have any problems building, this may be due to an outdated version of
Stack; you can update Stack via `stack upgrade`.

If this doesn't resolve the problem, please open an issue giving all relevant
details.