## System dependencies
BerkeleyDB is required by Pairfq and if it is not installed already, it can be installed through your package manager.

On Ubuntu:

    sudo apt-get install libdb-dev libdb++-dev

On Fedora:

    sudo yum install db4 db4-devel

On Mac OS X you can use homebrew:

    brew install berkeley-db

Or, you may have to install from source on Mac. To do so, download [BerkeleyDB 5](http://www.oracle.com/technetwork/database/database-technologies/berkeleydb/downloads/index-082944.html) and try these commands:

    tar -xzvf db-5.1.19.tar.gz
    cd db-5.1.19/build_unix
    ../dist/configure --disable-replication --prefix=/usr/local
    make
    make install

## Perl dependencies

If [cpanminus](https://metacpan.org/pod/App::cpanminus) is used to install Pairfq from github, then the Perl dependencies will be installed automatically. If you have cloned the repo, or manually downloaded a release however, you will need to install the Perl dependencies yourself. If you run the `Makefile.PL` script and see a message about missing 'BerkeleyDB' for example, here is how you can install that module with the CPAN shell:

    perl -MCPAN -e 'install BerkeleyDB'

If you have cpanminus installed, you can install the Perl dependencies with the following command:

    cd Pairfq
    cpanm --installdeps .
