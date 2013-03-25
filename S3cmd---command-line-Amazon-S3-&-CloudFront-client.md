**Amazon S3** is a reasonably priced data storage service aimed at two main usage scenarios:

1. _Off-site backups_ - upload your files to the reliable Amazon S3 storage and don't worry about handling backup tapes or external hard drives. Files are only readable by the authorised users and can optionally be encrypted for a greater security.
1. _Serving public files_ - quite the opposite of the above - upload your static contents (program packages, video files, images) to S3 as a _public content_ and directly link them from your website. Operators of those very busy websites can take it one step further and use _Amazon CloudFront_ - cheap and reliable CDN (Content Delivery Network) - to serve the files worldwide from a central S3 location.

**S3cmd** is a _command line tool_ for uploading, retrieving and managing data in Amazon S3. It is best suited for _power users_ who don't fear the command line. It is also ideal for scripts, automated backups triggered from cron, etc.

**S3cmd** is an open source project available under GNU Public License v2 (GPLv2) and is _free_ for both commercial and private use. You will only have to pay Amazon for using their storage. None of these money go to S3cmd developers.

Unless, of course, you decide to [**donate to s3cmd project**](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=KZXBBF4PAEBVY) via PayPal.

## [Download](http://sourceforge.net/projects/s3tools/files/s3cmd/)

* The most up to date _s3cmd source code_ is kept in a [GIT repository](https://github.com/s3tools/s3cmd) here on GitHub. 
* [Official releases](http://sourceforge.net/projects/s3tools/files/s3cmd/) can be downloaded from SourceForge.
* Packages for many major Linux distributions are available from their respective repositories, e.g. from Fedora or OpenSUSE contrib repos. Alternatively check out our [download page](http://s3tools.org/download).

## How To

(please contribute some HowTos to this Wiki)