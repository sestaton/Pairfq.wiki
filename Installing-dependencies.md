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