# Creating a release

* Create a release/tag on GitHub from master.
* Download the `.tar.gz` source from your release.
* Run `shasum -a 256 [filename]` on your downloaded file.
* Update `s1-docker.rb` with the shasum and the release version.
* Push to master.
* Your new version should be available to install/upgrade.