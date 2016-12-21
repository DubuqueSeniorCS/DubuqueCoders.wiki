It turns out that Snapchat accidentally used up a lot of resources of the NTP pool.

This happened because they wanted to get the time for every snapchat iOS client, but used the defaults, which contacted 9 different servers.  



# Root post:

https://news.ycombinator.com/item?id=13219800

https://news.ntppool.org/2016/12/load/

Mailing list link with Snapchat comments:

https://mailman.nanog.org/pipermail/nanog/2016-December/089610.html

the library:

https://github.com/jbenet/ios-ntp/blob/master/ios-ntp-lib/NetworkClock.m#L121

The Github issue:

https://github.com/jbenet/ios-ntp/issues/47

The diff:

https://github.com/jbenet/ios-ntp/commit/f08758851ffd1804561e10693129a189a36ad620#diff-52f81e03830c88a5ff92ced807eff577L121



