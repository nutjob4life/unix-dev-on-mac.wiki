It's been viable to do UNIX-style development on Mac OS X for some time now, but with the release of Mac OS X 10.11 "El Capitan", things have gotten woefully difficult.  Previously, I had used [buildout.python](https://github.com/collective/buildout.python) to get a better Python than the system-provided one.  For other tools, a quick `configure --prefix=$HOME/Tools; make; make install` would be all it took.  A few `-L` and `-I` in `LDFLAGS` and `CPPFLAGS` and I'd be back in business.  I didn't even have to use [Brew](http://brew.sh).

"El Capitan" took quite a lot of that away.

At least we can still get *some* command-line tools:

    xcode-select --install

OK, let's get cracking:

# Python

Rebuilding the `buildout.python` proved to be problematic as successfully getting to the `ez_install` steps fails because it cannot read `https` style URLs.  That means the built-Python doesn't have SSL support.  Why would that be?

# OpenSSL

OpenSSL comes with Mac OS X 10.11, but the *development libraries and headers are no longer provided*.  Breaking down and installing Brew seems to have been the quickest and least painful way to move forward:

    ruby -e `curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install`
    rehash
    brew install openssl
    brew link --force

# Back to Python

Since we've broken down and used Brew, we may as well use Brew for Python as well:

    brew install python

We'll treat that as the new *system* Python (ignoring Mac OS X's) and keep it pristine.  The only packages we'll allow to be installed in it will be `setuptool` and `virtualenv`:

    /usr/local/bin/pip2.7 install --upgrade setuptools
    /usr/local/bin/pip2.7 install virtualenv

## Python LDAP

A lot of Python code I develop needs to speak to LDAP servers.  But even this simple buildout fails:

    [buildout]
    parts = python
    [python]
    recipe = zc.recipe.egg
    eggs = python-ldap

It fails during compilation of the C extension on line:

    #include <sasl.h>

But there *is* `sasl.h`:

    /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.11.sdk/usr/include/sasl/sasl.h

We cannot just symlink that into `/usr/include/sasl`, though.  In fact, there is no `/usr/include`.  So, let's make it:

    % sudo install -d -o root -g root /usr/include
    Password:
    install: root: Invalid argument

WTF?  

Apparently "El Capitan" includes [System Integrity Protection](https://support.apple.com/en-us/HT204899), and paths in `/usr` can't be modified—even by `root`.

Wow.

Well, we still have `/usr/local`:

    cd /usr/local/include
    ln -s `xcrun --show-sdk-path`/usr/include/ldap.h
    ln -s `xcrun --show-sdk-path`/usr/include/ldap_cdfs.h
    ln -s `xcrun --show-sdk-path`/usr/include/ldap_features.h
    ln -s `xcrun --show-sdk-path`/usr/include/ldap_schema.h
    ln -s `xcrun --show-sdk-path`/usr/include/ldap_utf8.h
    mkdir sasl
    cd sasl
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/gai.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/hmac-md5.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/md5.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/md5global.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/prop.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/sasl.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/saslplug.h
    ln -s `xcrun --show-sdk-path`/usr/include/sasl/saslutil.h

*Now* we can finally build Python LDAP (but it must be version 2.4.22+ as earlier versions don't look in `/usr/local`).

## Pillow

If you're doing anything image-related within Python, you're no doubt using Pillow.  And although you might be tempted to think JPEG and zlib are available, think again, bat man:

    brew install jpeg
    cd /usr/local/include
    ln -s `xcrun --show-sdk-path`/usr/include/zlib.h

You should now be able to `pip install` or `easy_install` or refer to "Pillow" in a buildout.
